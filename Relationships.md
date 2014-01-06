There's an extension for that

The YapDatabaseRelationship extension allows you to create a "relationship" between any two objects in the database. If you're familiar with Core Data, it works very much the same way.

## Graph concepts

In common graph parlance, each object is called a node, and the line between the two nodes is called an edge.

(nodeA) -----> (nodeB)
         edge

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

(player) ----------> (avatar)
          @"avatar",[YDB_DeleteDestinationIfSourceDeleted]

The sourceNode is the "player" object, and the destination node is the "avatar" object.

If it is more convenient for you, you could easily create the same node in reverse, and get the exact same effect:

(avatar) ----------> (player)
          @"player"[YDB_DeleteSourceIfDestinationDeleted]
          
It doesn't make any difference which way you do it. Whichever is easiest, or most convenient for you.

#### Parent -> children relationships (one-to-many)

This is really the exact same as the example above. You just create multiple edges. For example, the parent object is a "Person", and the child objects are "PhoneNumber"s. Like a contacts application, a person may have multiple phone numbers.

So you could create the edges like this:

(person) ----------> (phoneNumber1)
          @"number"[YDB_DeleteDestinationIfSourceDeleted]
(person) ----------> (phoneNumber2)
          @"number"[YDB_DeleteDestinationIfSourceDeleted]
(person) ----------> (phoneNumber3)
          @"number"[YDB_DeleteDestinationIfSourceDeleted]

And again, you could alternatively do the inverse:

(phoneNumber1) ----------> (person)
                @"number"[YDB_DeleteSourceIfDestinationDeleted]
(phoneNumber2) ----------> (person)
                @"number"[YDB_DeleteSourceIfDestinationDeleted]
(phoneNumber3) ----------> (person)
                @"number"[YDB_DeleteSourceIfDestinationDeleted]

#### Parent -> child relationship + Notify

Revisiting the first example (parent -> child relationship), what happens if we delete the "avatar"? We know if we delete the "player", then the "avatar" gets automatically deleted. But what about the reverse? This might be important if there is a person.avatarKey property, and we want to nilify that property if the avatar is deleted.

(player) ----------> (avatar)
          @"avatar",[YDB_DeleteDestinationIfSourceDeleted | YDB_NotifyIfDestinationDeleted]
          
This is an example of combining rules to meet your needs. Thus if the avatar is deleted, a hook method is invoked which allows you to set the person.avatarKey to nil.

#### Reference counting relationship

There may be times when you place items in the database which have multiple parents. Here are a few examples:

- You're making a real estate application, and you download neighborhood information on demand. (Think crime statistics, school districts, etc.) You may want to keep this information around until the properties in the neighborhood get removed. And there may be multiple properties in a single neighborhood that reference the info.

- You download a photo that belongs to a post. But a bunch of other people forwarded/reposted/retweeted the same post, and their post has the same photoId. And you want to automatically delete the photo when all the associated posts expire from the client side database.

These situations are easily handled with YapDatabaseRelationship, using a simple reference counting type scheme. Here's how it works:

(property1) ----------------> (neighborhoodInfo)
             @"neighborhood"[YDB_DeleteDestinationIfAllSourcesDeleted]
(property2) ----------------> (neighborhoodInfo)
             @"neighborhood"[YDB_DeleteDestinationIfAllSourcesDeleted]
(property3) ----------------> (neighborhoodInfo)
             @"neighborhood"[YDB_DeleteDestinationIfAllSourcesDeleted]

Now let's say that property1 gets deleted (maybe because it was sold, and thus no longer on the market). The extension will look at the edges in the database, and see if there are any others with the same name and destination node. In this case, it will find the edges from property2 & property3. And so the neighborhoodInfo will remain in the database, and only the first edge is deleted. But when property2 & property3 are eventually deleted (and if no other edges were added with the same name, pointing at the same neighborhoodInfo), then the neighborhoodInfo gets automatically deleted.

## YapDatabaseRelationshipNode protocol

Many key/value stores don't have any notion of relationships. Everything in the database has an explicit identifier (collection/key tuple), so if you want to specify a relationship between two objects, it's a rather straight-forward exercise to add it to your data model. For example, consider a standard parent->child relationship:

```objective-c
@interface Person : NSObject <NSCoding>
//...
@property (nonatomic, copy, readwrite) NSString *childKey;
// ...
@end
```

Thus, given a parent you can easily fetch the child:

```objective-c
[databaseConnection readWithBlock:(YapDatabaseReadTransaction *transaction){
    Person *parent = [transaction objectForKey:parentId inCollection:@"persons"];
    Person *child = [transaction objectForKey:parent.childKey inCollection:@"persons"];
}];
```

The YapDatabaseRelationshipNode protocol builds atop this standard pattern. It allows you to keep your data structured in this standard style, and provides a hook for your objects to report back what relationships they have. For example, if we were implementing the Person object (from above):

```objective-c
@implementation Person
@synthesize childKey;

// This method gets automatically called when the object is set/replaced in the database.
- (NSArray *)yapDatabaseRelationshipEdges
{
    if (childKey == nil) return nil;
    
    YapDatabaseRelationshipEdge *edge =
      [YapDatabaseRelationshipEdge edgeWithName:@"child"
                                 destinationKey:childKey
                                     collection:@"persons"
                                nodeDeleteRules:YDB_DeleteDestinationIfSourceDeleted];
    return @[ edge ];
}

@end
```

The benefit here is that the code that creates the edges for you is intimately tied to your existing structure. So you can just set objects in the database without having to worry about simultaneously creating the edges. The extension handles invoking the yapDatabaseRelationship method(s) automatically. Plus, if you already have a bunch of code that creates/modifies Person objects, you don't have to modify any of it.

## Manual edge creation

Coming soon...