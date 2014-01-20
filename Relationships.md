_There's an extension for that._

The YapDatabaseRelationship extension allows you to create a "relationship" between any two objects in the database. If you're familiar with relationships in Core Data, it works very much the same way.

## Graph concepts

In common graph parlance, each object is called a node, and the line between the two nodes is called an edge.

<pre>
(nodeA) -----> (nodeB)
         edge
</pre>
YapDatabaseRelationship allows you to specify the edges, along with a rule to specify what should happen if one of the 2 nodes gets deleted from the database.

The edges are directional, however the associated rules are bidirectional. Thus you can create the edge in either direction, and setup the node delete rules to match whatever you need.

In terms of edge direction, the edge starts from the "source" node. (nodeA in the example above)
And the object at the other end of the edge is called the "destination" node. (nodeB in the example above)

Every edge has a name. Which is simply a string that you define, which can be anything you want (except nil). The name is useful when searching the graph for particular edges. And it also comes into play when you create one-to-many, or many-to-many relationships.

Every edge also has a property called the 'nodeDeleteRules'. This is a bitmask, which you can specify using the following constants:

```objective-c
enum {
	// notify only
	YDB_NotifyIfSourceDeleted      = 1 << 0,
	YDB_NotifyIfDestinationDeleted = 1 << 1,
	
	// one-to-one
	YDB_DeleteSourceIfDestinationDeleted = 1 << 2,
	YDB_DeleteDestinationIfSourceDeleted = 1 << 3,
	
	// one-to-many & many-to-many
	YDB_DeleteSourceIfAllDestinationsDeleted = 1 << 4,
	YDB_DeleteDestinationIfAllSourcesDeleted = 1 << 5,
};
typedef int YDB_NodeDeleteRules;
```

Note that because it is a bitmask, you can combine multiple rules together. But not all rule combinations are legal (because they don't make logical sense, as you'll see shortly).

Let's look at a few examples:

#### Parent -> child relationship (one-to-one)

In this situation, the "parent" owns the "child", and the child object should be removed from the database if the parent is removed from the database. Usually the child object is a part of the parent, and only makes sense if the parent exists. For example, the parent object is a "Player", and the child object is an "Avatar".

So you could create the edge like this:
<pre>
(player) ----------> (avatar)
          @"avatar",[YDB_DeleteDestinationIfSourceDeleted]
</pre>
The sourceNode is the "player" object, and the destination node is the "avatar" object. The edge name is "avatar", and the edge nodeDeleteRules specify that if the player object (source) is deleted, then the avatar object (destination) should be automatically deleted.

If it is more convenient for you, you could easily create the same edge in reverse, and get the exact same effect:
<pre>
(avatar) ----------> (player)
          @"player"[YDB_DeleteSourceIfDestinationDeleted]
</pre>        
It does not make any difference which way you do it. Whichever is easiest, or most convenient for you.

#### Parent -> children relationships (one-to-many)

This is really the exact same as the example above. You just create multiple edges. For example, the parent object is a "Contact", and the child objects are "PhoneNumber"s. Because a contact may have multiple phone numbers.

So you could create the edges like this:
<pre>
(contact) ----------> (phoneNumber1)
           @"number"[YDB_DeleteDestinationIfSourceDeleted]
(contact) ----------> (phoneNumber2)
           @"number"[YDB_DeleteDestinationIfSourceDeleted]
(contact) ----------> (phoneNumber3)
           @"number"[YDB_DeleteDestinationIfSourceDeleted]
</pre>
And again, you could alternatively do the inverse:
<pre>
(phoneNumber1) ----------> (contact)
                @"number"[YDB_DeleteSourceIfDestinationDeleted]
(phoneNumber2) ----------> (contact)
                @"number"[YDB_DeleteSourceIfDestinationDeleted]
(phoneNumber3) ----------> (contact)
                @"number"[YDB_DeleteSourceIfDestinationDeleted]
</pre>
#### Parent -> child relationship + Notify

Revisiting the first example (parent -> child relationship), what happens if we delete the "avatar"? We know if we delete the "player", then the "avatar" gets automatically deleted. But what about the reverse? This might be important if there is a person.avatarKey property, and we want to nilify that property if the avatar is deleted.
<pre>
(player) ----------> (avatar)
          @"avatar",[YDB_DeleteDestinationIfSourceDeleted | YDB_NotifyIfDestinationDeleted]
</pre>          
This is an example of combining rules to meet your needs. Thus if the avatar is deleted, a hook method is invoked which allows you to set the person.avatarKey to nil.

#### Reference counting relationship

There may be times when you place items in the database which have multiple parents. Here are a few examples:

- You're making a real estate application, and you download neighborhood information on demand. (Think crime statistics, school districts, etc.) You may want to keep this information around until the properties in the neighborhood get removed. And there may be multiple properties in a single neighborhood that reference the info.

- You download a photo that belongs to a post. But a bunch of other people forwarded/reposted/retweeted the same post, and their post has the same photoId. And you want to automatically delete the photo when all the associated posts expire from the client side database.

These situations are easily handled with YapDatabaseRelationship, using a simple reference counting type scheme. Here's how it works:
<pre>
(property1) ----------------> (neighborhoodInfo)
             @"neighborhood"[YDB_DeleteDestinationIfAllSourcesDeleted]
(property2) ----------------> (neighborhoodInfo)
             @"neighborhood"[YDB_DeleteDestinationIfAllSourcesDeleted]
(property3) ----------------> (neighborhoodInfo)
             @"neighborhood"[YDB_DeleteDestinationIfAllSourcesDeleted]
</pre>
Now let's say that property1 gets deleted (maybe because it was sold, and thus no longer on the market). The extension will look at the edges in the database, and see if there are any others with the same name and destination node. In this case, it will find the edges from property2 & property3. And so the neighborhoodInfo will remain in the database, and only the first edge is deleted. But when property2 & property3 are eventually deleted (and if no other edges were added with the same name, pointing at the same neighborhoodInfo), then the neighborhoodInfo gets automatically deleted.

## YapDatabaseRelationshipNode protocol

Many key/value stores don't have any notion of relationships. Everything in the database has an explicit identifier (collection/key tuple), so if you want to specify a relationship between two objects, it's a rather straight-forward exercise to add it to your data model. For example, consider the standard parent->child relationship:

```objective-c
@interface Player : NSObject <NSCoding>
//...
@property (nonatomic, copy, readwrite) NSString *avatarKey;
// ...
@end
```

Thus, given a player object you can easily fetch the avatar:

```objective-c
[databaseConnection readWithBlock:(YapDatabaseReadTransaction *transaction){
    Player *player = [transaction objectForKey:playerId inCollection:@"players"];
    Avatar *avatar = [transaction objectForKey:player.avatarKey inCollection:@"avatars"];
}];
```

The YapDatabaseRelationshipNode protocol builds atop this standard pattern. It allows you to keep your data structured in this standard style, and provides a hook for your objects to report back what relationships they have. For example, if we were implementing the Player object (from above):

```objective-c
@implementation Player
@synthesize avatarKey;

// This method gets automatically called when the object is set/replaced in the database.
- (NSArray *)yapDatabaseRelationshipEdges
{
    if (avatarKey == nil) return nil;
    
    YapDatabaseRelationshipEdge *edge =
      [YapDatabaseRelationshipEdge edgeWithName:@"avatar"
                                 destinationKey:avatarKey
                                     collection:@"avatars"
                                nodeDeleteRules:YDB_DeleteDestinationIfSourceDeleted];
    return @[ edge ];
}

@end
```

The benefit here is that the code that creates the edges for you is intimately tied to your existing structure. So you can just set objects in the database without having to worry about simultaneously creating the edges. The extension handles invoking the yapDatabaseRelationship method(s) automatically. Plus, if you already have a bunch of code that creates/modifies Player objects, you don't have to modify any of it.

You may also notice that you can delete the avatar from the database by simply setting player.avatarKey to nil. For example:

```objective-c
[databaseConnection readWriteWithBlock:(YapDatabaseReadWriteTransaction *transaction){
    Player *player = [transaction objectForKey:playerId inCollection:@"players"];
    
    Player *updatedPlayer = [player copy];
    updatedPlayer.avatarKey = nil;

    [transaction setObject:updatedPlayer forKey:playerId inCollection:@"players"];

    // The setObject::: method above will automatically invoke the yapDatabaseRelationshipEdges method.
    // And since avatarKey is now nil, it will return zero edges.
    // The manual deletion of this edge, will automatically delete the avatar for us ! :)
}];
```
## Manual edge creation

Coming soon...

## Querying for edges

You can query the database to find particular edges using any combination of of the following:
- edge name
- source node
- destination node

For example, if you wanted to find all phone numbers for a particular contact:

```objective-c
// Get the contact, and all phone numbers
[databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){
    // Fetch the contact
    Contact *contact = [transaction objectForKey:contactId inCollection:@"contacts"];
    
    // Fetch all the phone numbers for the contact
    [[transaction ext:@"relationships"] enumerateEdgesWithName:@"number"
                                                     sourceKey:contactId
                                                    collection:@"contacts"
                                                    usingBlock:(YapDatabaseRelationshipEdge *edge, BOOL *stop){
        [edges addObject:edge];
    }]
}];
```

See YapDatabaseRelationshipTransaction.h for more enumerate methods. There are also similar versions of these methods if you just want to grab the edge count.

## Graph Processing

In order to optimize database access, the YapDatabaseRelationship extension performs its node deletion processing just before the commit. That is, after all the code in your transaction block has finished. For example:

```objective-c
[databaseTransaction readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){
    
    Player *player = [transaction objectForKey:playerId inCollection:@"players"];
    NSString *avatarId = player.avatarKey;

    // (player) ----------> (avatar)
    //           @"avatar",[YDB_DeleteSourceIfDestinationDeleted]
    
    [transaction removeObjectForKey:playerId inCollection:@"players"];

    BOOL huh = [transaction hasObjectForKey:avatarId inCollection:@"avatars"];
    // huh == YES !!!
    // Why?
    // Because the YapDatabaseRelationship extension runs the node deletion processing at the very end
    // of the transaction, after our code has run.
}];

[databaseTransaction readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){

    BOOL iSee = [transaction hasObjectForKey:avatarId inCollection:@"avatars"];
    // iSee == NO
    // Because the avatar was deleted in accordance with the nodeDeleteRules of the edge.
}];
```

This optimization allows the extension to optimize cache access, and also allows it to skip deletion attempts on objects that you manually delete. For example, if you manually delete both the player and related avatar, the extension will see this, and then knows it only needs to remove the edge from the database.

However, you can manually invoke the 'flush' method to force the extension to run all its processing code. This may be useful when testing to ensure everything is getting deleted properly.

```objective-c
[databaseTransaction readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){
    
    Player *player = [transaction objectForKey:playerId inCollection:@"players"];
    NSString *avatarId = player.avatarKey;

    // (player) ----------> (avatar)
    //           @"avatar",[YDB_DeleteSourceIfDestinationDeleted]
    
    [transaction removeObjectForKey:playerId inCollection:@"players"];

    [[transaction ext:@"relationships"] flush]; // run node deletion processing now

    BOOL iSee = [transaction hasObjectForKey:avatarId inCollection:@"avatars"];
    // iSee == NO
    // Because the avatar was deleted in accordance with the nodeDeleteRules of the edge.
}];
```

One other thing to note about delayed graph processing: It allows to you create edges to nodes that don't exist yet. For example:

```objective-c
[databaseTransaction readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){
    
    // Add the player to the database
    [transaction setObject:player forKey:player.playerId inCollection:@"players"];
    
    // At the point that we add the object to the database above,
    // the relationships extension will automatically query the player object for its edges.
    // Now, at this point, it will return an edge that points to the avatar.
    // But we haven't added the avatar to the database yet. Is that OK?
    // The answer is YES. Because the extension will wait till our transaction completes before
    // requiring the edge node actually exists.
    // So as long as we also add the avatar during this transaction, everything works fine.
    
    [transaction setObject:avatar forKey:avatar.avatarId inCollection:@"avatars"];
}];
```