_There's an extension for that._

The YapDatabaseRelationship extension allows you to create a "relationship" between any two objects in the database. If you're familiar with relationships in Core Data, it works very much the same way.

-   [Graph concepts](#graph_concepts)
  - [Example 1: Parent -> child relationship (one-to-one)](#parent_child_relationship)
  -   [Example 2: Parent -> children relationships (one-to-many)](#parent_children_relationships)
  -   [Example 3: Parent -> child relationship + Notify (weak)](#parent_child_relationship_notify)
  -   [Example 4: Reference counting relationship](#reference_counting_relationship)
- [Relationships with files](#relationships_with_files)
  - [Example 1: Parent -> file (one-to-one)](#parent_file_relationship)
  - [Example 2: Reference counting a file](#reference_counting_a_file)
- [Edge creation](#edge_creation)
  - [Manual edge creation](#manual_edge_creation)
  - [YapDatabaseRelationshipNode protocol](#yapdatabaserelationshipnode_protocol)
  - [Pros & Cons](#pros_cons)
- [Notify](#notify)
- [Querying for edges](#querying_for_edges)
- [Differences with Core Data](#differences_with_core_data)
- [Graph Processing](#graph_processing)
- [Notes](#notes)

&nbsp;

<a name="graph_concepts"/>

## Graph concepts

In common graph parlance, each object is called a node, and the line between the two nodes is called an edge.

<pre>
(nodeA) -----> (nodeB)
         edge
</pre>
YapDatabaseRelationship allows you to specify the edges, along with a rule to specify what should happen if one of the 2 nodes gets deleted from the database.

The edges are directional, however the associated delete rules are bidirectional. Thus you can create the edge in either direction, and setup the delete rules to match whatever you need.

In terms of edge direction, the edge starts from the "source" node (nodeA in the example above). And the object at the other end of the edge is called the "destination" node (nodeB in the example above).

Every edge has a name. This is simply a string that you define, which can be anything you want (except nil). The name is useful when searching the graph for particular edges. And it also comes into play when you create one-to-many, or many-to-many relationships.

Every edge also has a property called the 'nodeDeleteRules'. This is a bitmask, which you can specify using the following constants:

```swift
struct YDB_NodeDeleteRules: OptionSet {

  let rawValue: Int

  // notify only
  static let notifyIfSourceDeleted      = YDB_NodeDeleteRules(rawValue: 1 << 0)
  static let notifyIfDestinationDeleted = YDB_NodeDeleteRules(rawValue: 1 << 1)
      
  // one-to-one
  static let deleteSourceIfDestinationDeleted = YDB_NodeDeleteRules(rawValue: 1 << 2)
  static let deleteDestinationIfSourceDeleted = YDB_NodeDeleteRules(rawValue: 1 << 3)
  
  // one-to-many & many-to-many
  static let deleteSourceIfAllDestinationsDeleted = YDB_NodeDeleteRules(rawValue: 1 << 4)
  static let deleteDestinationIfAllSourcesDeleted = YDB_NodeDeleteRules(rawValue: 1 << 5)
}
```

Note that because it's a bitmask, you can combine multiple rules together. But not all rule combinations are legal (because they don't make logical sense, as you'll see shortly).

Let's look at a few examples:

&nbsp;

<a name="parent_child_relationship"/>

### Example 1: Parent -> child relationship (one-to-one)

In this situation, the "parent" owns the "child", and the child object should be removed from the database if the parent is removed from the database. Usually the child object is a part of the parent, and only makes sense if the parent exists. For example, the parent object is a "Player", and the child object is an "Avatar".

So you could create the edge like this:
<pre>
(player) ----------> (avatar)
          "avatar",[.deleteDestinationIfSourceDeleted]
</pre>

The sourceNode is the "player" object, and the destination node is the "avatar" object. The edge name is "avatar", and the edge nodeDeleteRules specify that if the player object (source) is deleted, then the avatar object (destination) should be automatically deleted as well.

If it is more convenient for you, you could easily create the same edge in reverse, and get the exact same effect:
<pre>
(avatar) ----------> (player)
          "player"[.deleteSourceIfDestinationDeleted]
</pre>        

It does not make any difference which way you do it. Whichever is easiest, or most convenient for you.

&nbsp;

<a name="parent_children_relationships"/>

### Example 2: Parent -> children relationships (one-to-many)

This is really the exact same as the example above. You just create multiple edges. For example, the parent object is a "Contact", and the child objects are "PhoneNumber"s. Because a contact may have multiple phone numbers.

So you could create the edges like this:
<pre>
(contact) ----------> (phoneNumber1)
           "number"[.deleteDestinationIfSourceDeleted]
(contact) ----------> (phoneNumber2)
           "number"[.deleteDestinationIfSourceDeleted]
(contact) ----------> (phoneNumber3)
           "number"[.deleteDestinationIfSourceDeleted]
</pre>

So basically, creating a "one-to-many" relationship is easy. You just create an edge for each relationship.

And again, you could alternatively do the inverse:
<pre>
(phoneNumber1) ----------> (contact)
                "contact"[.deleteSourceIfDestinationDeleted]
(phoneNumber2) ----------> (contact)
                "contact"[.deleteSourceIfDestinationDeleted]
(phoneNumber3) ----------> (contact)
                "contact"[.deleteSourceIfDestinationDeleted]
</pre>

&nbsp;

<a name="parent_child_relationship_notify"/>

### Example 3: Parent -> child relationship + Notify (weak)

In the first example (player -> avatar), we setup an edge that would automatically delete the "avatar" if the "player" was deleted. But what happens if we delete the "avatar"? This might be important if there is a person.avatarKey property, and we want to automatically set this property to nil if the avatar is deleted.

This is typically referred to as a "weak" relationship. And we can do something similar using the YapDatabaseRelationship extension.
<pre>
(player) ----------> (avatar)
          "avatar",[.deleteDestinationIfSourceDeleted, .otifyIfDestinationDeleted]
</pre>          

This is an example of combining rules to meet your needs. Here we've specified that if the player is deleted, the avatar should automatically be deleted as well. (Same as before.) But if only the avatar is deleted, a "notify" method is invoked on the player object which allows us to set the player.avatarKey property to nil.

The [Notify](#notify) section describes the notify method, how it works, and how to implement it.

&nbsp;

<a name="reference_counting_relationship"/>

### Example 4: Reference counting relationship

There may be times when you place items in the database which have multiple parents. Here are a few examples:

- You're making a real estate application, and you download neighborhood information on demand. (Think crime statistics, school districts, etc.) You may want to keep this information around until the properties in the neighborhood get removed. And there may be multiple properties in a single neighborhood that reference the info.

- You download a photo that belongs to a post. But a bunch of other people forwarded/reposted/retweeted the same post, and their post has the same photoId. And you want to automatically delete the photo when all the associated posts expire from the client side database.

These situations are easily handled with YapDatabaseRelationship, using a simple reference counting type scheme. Here's how it works:
<pre>
(property1) ----------------> (neighborhoodInfo)
             "neighborhood"[.deleteDestinationIfAllSourcesDeleted]
(property2) ----------------> (neighborhoodInfo)
             "neighborhood"[.deleteDestinationIfAllSourcesDeleted]
(property3) ----------------> (neighborhoodInfo)
             "neighborhood"[.deleteDestinationIfAllSourcesDeleted]
</pre>

Now let's say that property1 gets deleted (maybe because it was sold, and thus no longer on the market). The extension will look at the edges in the database, and see if there are any others with the same name and destination node. In this case, it will find the edges from property2 & property3. And so the neighborhoodInfo will remain in the database, and only the first edge is deleted. But when property2 & property3 are eventually deleted (and if no other edges were added with the same name, pointing at the same neighborhoodInfo), then the neighborhoodInfo gets automatically deleted.

&nbsp;

<a name="relationships_with_files"/>

## Relationships with files

Not all your data will be stored in the database. You'll likely choose to store some of your data directly on the file system. And there are very good reasons to do so.

Generally speaking, storing large files into the database isn't recommended. Apple's own recommendations for Core Data generally states:

> If fileSize > 1mb, then store the file on disk and reference the filePath from your database object

And these recommendations basically come directly from sqlite, because the sqlite database stores its data in pages. Which means storing a really big file into the database will require breaking it up into a bunch of pages, and then writing these pages to the database file. The pages might end up a bit scattered... And, long story short, for larger files it's pretty much guaranteed you're going to get better performance from directly using the file system. Both in terms of writing the file, and reading it back.

The most common example is images. Once images reach a certain size, you're going to get better performance from storing these images directly on the filesystem versus storing them in the database.

_For more detailed information on this topic (and statistics!), see the [FAQ: Should I store images in YapDatabase?](https://github.com/yapstudios/YapDatabase/wiki/Frequently-Asked-Questions#storing_images)._

Fortunately this kind of stuff is really easy to accomplish with YapDatabase. Because you can create an edge from an object-in-the-database to a file-on-the-filesystem ! You need only use a fileURL property in your objects:

<pre>
(object in the database) ----------> (file on the filesystem)
          "avatar",[.deleteDestinationIfSourceDeleted]
</pre>

For example, we may represent all the information about a Player in our database object. But the player's avatar may be a rather big image. So we store that directly on the file system, and reference it's location within the player object.

The YapDatabaseRelationship extension supports this architecture, and can be used to automatically delete the external file for you automatically!

Let's look at a few examples:

&nbsp;

<a name="parent_file_relationship"/>

### Example 1: Parent -> file (one-to-one)

In this situation, the "parent" object "owns" the file, and the file should be deleted from the file system if the parent is removed from the database. For example, the parent object is a "Player", and the file is an image associated with the player.

So you could create the edge like this:
<pre>
(player) ----------> (avatar image stored on the filesystem)
          "avatar",[.deleteDestinationIfSourceDeleted]
</pre>

You'll notice this looks no different than a relationship between two objects in the database. And that's by design. Internally, the relationship extension has some extra code to handle files, and it simply performs a file deletion (rather than an object deletion) at the appropriate time.

So if the player object (source) is deleted, then the avatar file (destination) will be automatically deleted as well.

&nbsp;

<a name="reference_counting_a_file"/>

### Example 2: Reference counting a file

As you'd expect, this works exactly the same as a reference counting relationship between 2 objects in the database. (Like example 4 above.) But in this situation, one of the nodes is a file.

<pre>
(city) --------------> (stateFlag image on the filesystem)
         "stateFlag"[.deleteDestinationIfAllSourcesDeleted]
(city) --------------> (stateFlag image on the filesystem)
         "stateFlag"[.deleteDestinationIfAllSourcesDeleted]
(city) --------------> (stateFlag image on the filesystem)
         "stateFlag"[.deleteDestinationIfAllSourcesDeleted]
</pre>

This allows you to share a file between a bunch of different objects in the database. And if all the objects that reference the file get deleted, then the database automatically deletes the file for you.

IMPORTANT: **The relationship extension does NOT monitor the filesystem.** So you CANNOT, for example, use a nodeDeleteRule that specifies that if the file gets deleted, then the corresponding database object gets deleted. This won't work. If you need such functionality, then you'll need to write it yourself. Most likely, you're the one deleting the file(s) anyway. And if not... this kind of functionality isn't really feasible, because the file deletion is occurring outside the scope of a transaction, and thus there would be edge cases.

&nbsp;

<a name="edge_creation"/>

## Edge creation

There are two ways in which you can create an edge:

1. Manually add the edge by invoking a method of YapDatabaseRelationship
2. Implement the YapDatabaseRelationshipNode protocol for some of your objects

Multiple ways exist for convenience. You can use either. In fact, you can use both at the same time. So perhaps it's easier to manually add edgeA, but easier to use the YapDatabaseRelationshipNode protocol for edgeB. No problem.

<a name="manual_edge_creation"/>

### Manual edge creation

There are methods to add & remove edges in YapDatabaseRelationshipTransaction:

```objective-c
@interface YapDatabaseRelationshipTransaction (ReadWrite)

- (void)addEdge:(YapDatabaseRelationshipEdge *)edge;

- (void)removeEdge:(YapDatabaseRelationshipEdge *)edge withProcessing:(YDB_NotifyReason)reason;
- (void)removeEdgeWithName:(NSString *)edgeName
                 sourceKey:(NSString *)sourceKey
                collection:(NSString *)sourceCollection
            destinationKey:(NSString *)destinationKey
                collection:(NSString *)destinationCollection
            withProcessing:(YDB_NotifyReason)reason;


// ...
```

And the YapDatabaseRelationshipEdge class has a rather straight-forward interface:

```objective-c
@interface YapDatabaseRelationshipEdge : NSObject <NSCoding, NSCopying>

@property (nonatomic, copy, readonly) NSString *name;

@property (nonatomic, copy, readonly) NSString *sourceKey;
@property (nonatomic, copy, readonly) NSString *sourceCollection;

@property (nonatomic, copy, readonly) NSString *destinationKey;
@property (nonatomic, copy, readonly) NSString *destinationCollection;

@property (nonatomic, assign, readonly) YDB_NodeDeleteRules nodeDeleteRules;

// ...
```

For manual edge creation, you generally just add the edge at the same time you add the objects. For example:

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){

    [transaction setObject:newPlayer forKey:newPlayer.playerId inCollection:@"players"];
    [transaction setObject:newPlayerAvatar forKey:newPlayer.playerId inCollection:@"avatars"];

    YapDatabaseRelationshipEdge *edge = 
      [YapDatabaseRelationshipEdge edgeWithName:@"avatar"
                                      sourceKey:newPlayer.playerId
                                     collection:@"players"
                                 destinationKey:newPlayer.playerId
                                     collection:@"avatars"
                                nodeDeleteRules:YDB_DeleteDestinationIfSourceDeleted];

    [[transaction ext:@"relationships"] addEdge:edge];
}];
```

<a name="yapdatabaserelationshipnode_protocol"/>

### YapDatabaseRelationshipNode protocol

Many key/value stores don't have any notion of relationships. Everything in the database has an explicit identifier (collection/key tuple), so if you want to specify a relationship between two objects, it's a rather straight-forward exercise to add it to your data model. For example, consider this "relationship":

```objective-c
@interface Song : NSObject <NSCoding>
//...
@property (nonatomic, copy, readwrite) NSString *albumId;
@property (nonatomic, copy, readwrite) NSString *artistId;
// ...
@end
```

Thus, given a song identifier, you can easily fetch the associated album & artist too:

```objective-c
[databaseConnection readWithBlock:(YapDatabaseReadTransaction *transaction){
    Song *song = [transaction objectForKey:songId inCollection:@"songs"];
    Album *album = [transaction objectForKey:song.albumId inCollection:@"albums"];
    Artist *artist = [transaction objectForKey:song.artistId inCollection:@"artists"];
}];
```

The YapDatabaseRelationshipNode protocol builds atop this standard pattern. It allows you to keep your data structured in this standard style, and provides a hook for your objects to report back what relationship edges they want. For example, if we were implementing the Song object (from above):

```objective-c
@interface Song : NSObject <NSCoding, YapDatabaseRelationshipNode>
//...
@property (nonatomic, copy, readwrite) NSString *albumId;
@property (nonatomic, copy, readwrite) NSString *artistId;
// ...
@end

@implementation Song

@synthesize albumId;
@synthesize artistId;

// This method gets automatically called when the object is inserted/updated in the database.
- (NSArray *)yapDatabaseRelationshipEdges
{
    YapDatabaseRelationshipEdge *albumEdge =
      [YapDatabaseRelationshipEdge edgeWithName:@"album"
                                 destinationKey:albumId
                                     collection:@"albums"
                                nodeDeleteRules:YDB_DeleteDestinationIfAllSourcesDeleted | YDB_DeleteSourceIfDestinationDeleted];
    
    // YDB_DeleteDestinationIfAllSourcesDeleted:
    //   automatically delete the album if all associated songs are deleted
    // YDB_DeleteSourceIfDestinationDeleted
    //   automatically delete this song if the album is deleted
    
    YapDatabaseRelationshipEdge *artistEdge =
      [YapDatabaseRelationshipEdge edgeWithName:@"artist"
                                 destinationKey:artistId
                                     collection:@"artists"
                                nodeDeleteRules:YDB_DeleteDestinationIfAllSourcesDeleted | YDB_DeleteSourceIfDestinationDeleted];
    
    // YDB_DeleteDestinationIfAllSourcesDeleted:
    //   automatically delete the artist if all associated songs are deleted
    // YDB_DeleteSourceIfDestinationDeleted
    //   automatically delete this song if the artist is deleted

    return @[ albumEdge, artistEdge ];
}

@end
```

The extension will invoke the 'yapDatabaseRelationshipEdges' method automatically. That is, if the object implements this method, then the extension will automatically invoke it when the object is first inserted into the database, and anytime the object is updated in the database. (I.E. When you invoke 'setObject:forKey:inCollection' or 'replaceObject:forKey:inCollection:'.)

(It is also recommended that you explicitly mark the object class as conforming to the YapDatabaseRelationshipNode protocol.)

<a name="pros_cons"/>

### Pros & Cons

> Two different ways to create an edge? Which do I choose? How do I decide?

Recall that you can use either technique. In fact, you can use both techniques simultaneously. So let's take a look at the pros & cons between the two techniques. This may help to reveal when you may prefer one technique to the other.

##### Manual edge management

Manual edge management is simple & straight-forward. And it tends to work best when the relationship is also simple & straight-forward. In the example above, an edge was manually created from a Player object to the player's Avatar object. You may have noticed that the avatar used the same key as the player:

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){

    [transaction setObject:newPlayer forKey:newPlayer.playerId inCollection:@"players"];
    [transaction setObject:newPlayerAvatar forKey:newPlayer.playerId inCollection:@"avatars"];

// ...
```

The situation is this: Every player has exactly 1 avatar. The key for the avatar is the same as the key for the player. (But the avatars are stored in a different collection.) A player might not have an avatar. In fact this is common for new players, who haven't set their avatar yet. This situation is automatically handled in code. If a database fetch for the avatar returns nil, then a standard placeholder avatar is used. And if an avatar is updated, this simply replaces the previously stored avatar.

So the Player object does not store an avatarId (not needed), and doesn't have any idea if an avatar exists (also not needed). Thus it may not be fitting to use the YapDatabaseRelationshipNode protocol within the Player object to create the edge. As for the avatar, this is actually just a UIImage. (Yes, you can directly store a UIImage in the database. UIImage conforms to the NSCoding protocol.) So we can't implement the YapDatabaseRelationshipNode protocol within the avatar class unless we do something goofy and undesirable like extend UIImage (if that's even possible), or create some kind of wrapper class.

So this use case lends itself naturally to manual edge management. If/when we add the avatar for the user, we can simply add the edge at this point.

But not all relationships are so simple...

##### YapDatabaseRelationshipNode protocol

The beauty of the YapDatabaseRelationshipNode protocol is that the code that creates the edges for you is intimately tied to your existing object model. In the example above, we had a Song object. And this object already had properties for the 'albumId' and 'artistId'. This means that you can use the YapDatabaseRelationshipNode protocol, implement the 'yapDatabaseRelationshipEdges' method within the Song object, and this code handles creating the proper edges for you everywhere. So if there are 10 different places in your code where a Song may get created and added to the database, you don't have to worry about each spot creating the proper edges too. That's automatically handled for you by the 'yapDatabaseRelationshipEdges' method.

There are some other cool things that the YapDatabaseRelationshipNode protocol can do for you too.

##### Simplified transition to relationship extension

Perhaps you already have code that manually does the equivalent of an edge with nodeDeleteRules. That is, you have some logic where if something gets deleted, you check the database somehow, and calculate if something else should get deleted. Following from the example above, if a song gets deleted then you check the database to see if that was the last song in the album. And if so then you delete the album too. 

Now you decide to switch to using the relationship extension. You'd like it to automatically handle these delete tasks for you. That way you can just delete the song, and the extension will automatically handle deleting the album (and artist) if needed. This will simplify your own code, and reduce your code size too. But how to make the transition? The database already has a bunch of songs in it... Which means edges need to be created for all these existing songs...

The YapDatabaseRelationshipNode protocol (and YapDatabaseRelationship extension) can greatly simplify this task. When you first create and register the YapDatabaseRelationship extension, it will automatically populate its list of edges by invoking the 'yapDatabaseRelationshipEdges' methods on objects already in the database. That is, it will automatically enumerate your Song objects, and populate its list of edges. So you get this transition "for free". If you were using manual edge management, you'd have to write this populate code yourself.

##### Edge updates

What happens if the user edits the song information, and changes the artist?

If using manual edge management, you will need to remove the old edge (song->oldArtist), and add the new edge (song->newArtist).

> What happens when I manually remove the edge?

You have control over how the relationship extension should handle a manually removed edge. That is, you can tell the relationship edge to act as if the source or destination node was deleted. This is done via the parameter passed to the removeEdge method(s):

- YDB_EdgeDeleted            : Do nothing. Simply remove the edge from the database.
- YDB_SourceNodeDeleted      : Act as if the source node was deleted.
- YDB_DestinationNodeDeleted : Act as if the destination node was deleted.

This allows you to tell the relationship extension whether or not to process the nodeDeleteRules of the edge. And, if so, in what manner.

In other words, you can remove an edge, and tell the relationship extension to pretend the source node was deleted (for example), even if you didn't actually delete the source node. This allows you to execute the nodeDeleteRules that exist on an edge, without actually deleting the node.

In this case, we'd want to use the YDB_SourceNodeDeleted option. That way the nodeDeleteRules will run as if the source node (song) was deleted, and delete the oldArtist if there are no other edges pointing to it.

If using the YapDatabaseRelationshipNode protocol, you needn't do much. In fact, all you need to do is change the song.artistId property. Everything else is handled for you.

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){

    Song *song = [transaction objectForKey:songId inCollection:@"songs"];
    song.artistId = newArtistId;

    [transaction setObject:song forKey:songId inCollection:@"songs"];
    // At this point, the YapDatabaseRelationship extension will query the song for its edges.
    // That is, it will invoke the yapDatabaseRelationshipEdges method.
    // The updated song object will return a different set of edges than it did previously.
    // The relationship extension will notice this change, delete the old edge,
    // and add the new one automatically.
}];
```

And when deleting the old edge (song->oldArtist), it will automatically run the nodeDeleteRules as if the source was deleted. Meaning it will "do the right thing" and delete the oldArtist if there were no other songs pointing to it.

<a name="notify"/>

## Notify

The YapDatabaseRelationshipNode protocol defines an optional method for being notified of a deleted edge:

```objective-c
- (nullable id)yapDatabaseRelationshipEdgeDeleted:(YapDatabaseRelationshipEdge *)edge
                                       withReason:(YDB_NotifyReason)reason;
```

This is designed to work with the ```YDB_NotifyIfSourceDeleted``` & ```YDB_NotifyIfDestinationDeleted``` flags, and can be used to implement weak relationships. (I.E. setting a property to nil when the item it references is deleted.)

Let's look at some example code (taken from Example #3 above):

```objective-c
@implementation Player

@synthesize avatarID;

- (nullable NSArray<YapDatabaseRelationshipEdge *> *)yapDatabaseRelationshipEdges
{
    if (avatarID == nil) return nil;

    YapDatabaseRelationshipEdge *edge = // (player) --> (avatar)
      [YapDatabaseRelationshipEdge edgeWithName:@"avatar"
                                 destinationKey:avatarID
                                     collection:@"avatars"
                                nodeDeleteRules:YDB_DeleteDestinationIfSourceDeleted | YDB_NotifyIfDestinationDeleted];
    
    // YDB_DeleteDestinationIfSourceDeleted:
    //   automatically delete the avatar if the player is deleted
    // YDB_NotifyIfDestinationDeleted
    //   automatically invoke "notify method" (below) if only avatar is deleted

    return @[ edge ];
}

- (nullable id)yapDatabaseRelationshipEdgeDeleted:(YapDatabaseRelationshipEdge *)edge
                                       withReason:(YDB_NotifyReason)reason
{
    if ([edge.name isEqualToString:@"avatar"])
    {
        // The "avatar" has been deleted.
        // Let's set the avatarID property to nil.
        
        id copy = [self copy];
        copy.avatarID = nil;

        return copy;
    }

    return nil;
}

@end
```

If you return an object from the ```yapDatabaseRelationshipEdgeDeleted:withReason:``` method, then the returned object automatically replaces the previous object in the database. Specifically, the code invokes ```replaceObject:forKey:inCollection:```. I.E. the object is replaced, but any existing metadata remains as is.

If you return nil, then your previous object remains as-is in the database.

<a name="querying_for_edges"/>

## Querying for edges

You can query the database to find particular edges using any combination of of the following:
- edge name
- source node
- destination node

For example, if you wanted to find all phone numbers for a particular contact:

```objective-c
// Get the contact, and all phone numbers
__block Contact *contact = nil;
NSMutableArray *numbers = [NSMutableArray array];
[databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){
    // Fetch the contact
    contact = [transaction objectForKey:contactId inCollection:@"contacts"];
    
    // Fetch all the phone numbers for the contact
    [[transaction ext:@"relationships"] enumerateEdgesWithName:@"number"
                                                     sourceKey:contactId
                                                    collection:@"contacts"
                                                    usingBlock:^(YapDatabaseRelationshipEdge *edge, BOOL *stop){
        PhoneNumber *number = [transaction objectForKey:edge.destinationKey inCollection:edge.destinationCollection];
        [numbers addObject:number];
    }];
}];
```

See YapDatabaseRelationshipTransaction.h for more enumerate methods. There are also similar versions of these methods if you just want to grab the edge count.

<a name="differences_with_core_data"/>

## Differences with Core Data

Since many developers are familiar with Core Data, it's instructive to point out some of the differences. (We will not be describing all the differences between Core Data and YapDatabase. Only those differences that apply to relationships in Core Data versus relationships in YapDatabase.)

In Core Data, you use the model editor to add a relationship to an entity. In doing so you specify what type of entity the relationship points to (it's class). And you are highly encouraged to create an inverse relationship. Which means editing the destination entity to point back to the source entity.

Some people mistakenly translate this as two edges. One from the source to the destination. And another from the destination back to the source. This is a mistake.

**With YapDatabaseRelationship there's no need to create inverse edges.**

Yes, the edge is "directional". But that doesn't mean anything. You can "traverse" the edge in either direction. So if you have the destination node, you can get the edge, and find the source node.

Edges are directional so code can better index and optimize things. It makes it easier to run queries when edges are directional, and you can specify either the source or destination. And I think you'll find that directional edges fit nicely into your mental model of the data graph.

> But if I don't specify an inverse edge, then how do I specify the inverse delete rule?

**The nodeDeleteRules of an edge are bi-directional.**

So even though an edge is "directional", you can specify what should happen if:
  - The source node is deleted
  - The destination node is deleted

To illustrate this concept, let's revisit some code from an example above. We were creating a database of songs, and we stored both Song objects & Album objects. The song object created an edge to the album object. However, the node delete rules specified the following:
  - If the song is deleted, then delete the album IF there are no other songs pointing to the album
  - If the album is deleted, then delete the song(s)

The code looked like this:

```objective-c
- (NSArray *)yapDatabaseRelationshipEdges
{
    YapDatabaseRelationshipEdge *albumEdge = // (artist) --> (album)
      [YapDatabaseRelationshipEdge edgeWithName:@"album"
                                 destinationKey:albumId
                                     collection:@"albums"
                                nodeDeleteRules:YDB_DeleteDestinationIfAllSourcesDeleted | YDB_DeleteSourceIfDestinationDeleted];
    
    // YDB_DeleteDestinationIfAllSourcesDeleted:
    //   automatically delete the album if all associated songs are deleted
    // YDB_DeleteSourceIfDestinationDeleted
    //   automatically delete this song if the album is deleted
    
    // ...

    return @[ albumEdge, artistEdge ];
}
```

Let's continue with this Song & Album example to illustrate another difference. If we were modeling the Album entity in Core Data, we would specify a one-to-many relationship. Thus we might end up with something like this:

```objective-c
@interface Album : NSManagedObject
@property (nonatomic, strong, readwrite) NSSet *songs;
// ...
```

**In YapDatabaseRelationship, when modeling a to-many relationship, you don't have to store the set of identifiers (if you don't want to).**

For example, if you were modeling the Album object for YapDatabase, you could choose not to store the list of songs. In fact, doing so is likely just useless overhead (both in terms of storage space, and additional work required on your part to always keep both the Song & Album objects in-sync).

Instead you have several other options to get the list of songs for a given album. One option is simply to query the relationship extension, and ask it to enumerate all the edges that are pointing to the Album:

```objective-c
[databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){
    
    // Get the album
    Album *album = [transaction objectForKey:albumId inCollection:@"albums"];
    
    // Get all the songs
    NSMutableArray *songs = [NSMutableArray array];
    [[transaction ext:@"relationship"] enumerateEdgesWithName:@"album"
                                               destinationKey:albumId
                                                   collection:@"albums"
                                                   usingBlock:^(YapDatabaseRelationshipEdge *edge, BOOL *stop){
        Song *song = [transaction objectForKey:edge.sourceKey inCollection:edge.sourceCollection];
        [songs addObject:song];
    }];
}];
```

This is one option. Probably not even the best one. Most likely you're planing on displaying all the songs in a tableView. Which means that a better solution is to use the YapDatabaseView extension. This could give you a pre-sorted song list for the given album. (And even change notifications so you could animate changes to the list of songs.) The point is, you don't have to do things one way. You can decide what works best for you given the requirements of the application.

I used Core Data extensively for many years before I created YapDatabase. One of the things I learned is that relationships in Core Data can create a significant amount of overhead. But it's difficult to do without them because simple "objectForKey" lookups aren't so simple in Core Data. A key/value database changes this dramatically. **One of the key concepts to understand when switching to YapDatabase is that relationships can be implicit or explicit.**

By "implicit relationship" I mean that you don't create an edge (with the relationships extension) between two objects. You just have properties that point to each other. Like this:

```objective-c
@interface Car : NSObject <NSCoding>
@property (nonatomic, strong, readwrite) NSString *makeId; // E.g. points to Ford
@end
```

So a Car object might have an "implicit relationship" to the Ford object. But there may be no reason to create an explicit graph edge from the Car object to the Ford object. An "explicit relationship" would have a corresponding graph edge.

**With YapDatabase, explicit relationships are often unneeded.** Implicit relationships handle the majority of use cases (and without any additional overhead). **The primary reason to create explicit relationships is to make use of the nodeDeleteRules.** If you don't need the nodeDeleteRules, there's usually little reason to create a graph edge. (The query capabilities can usually be handled better by a view or secondary indexing.)

So if you're coming to YapDatabase with a strong background in Core Data, keep in mind that YapDatabase has both implicit and explicit relationships. So for every relationship in your data model, just ask yourself the following question:

**Does this relationship require nodeDeleteRules?**

If the answer is NO (either because they're not needed, or because you already have code to handle it), then an explicit relationship (graph edge) is likely unnecessary.

<a name="graph_processing"/>

## Graph Processing

In order to optimize database access, the YapDatabaseRelationship extension performs its node deletion processing just before the commit. That is, after all the code in your transaction block has finished. For example:

```objective-c
[databaseConnection readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){
    
    Player *player = [transaction objectForKey:playerId inCollection:@"players"];
    NSString *avatarId = player.avatarKey;

    // (player) ----------> (avatar)
    //           @"avatar",[YDB_DeleteDestinationIfSourceDeleted]
    
    [transaction removeObjectForKey:playerId inCollection:@"players"];

    BOOL huh = [transaction hasObjectForKey:avatarId inCollection:@"avatars"];
    // huh == YES !!!
    // Why?
    // Because the YapDatabaseRelationship extension runs the node deletion processing at the very end
    // of this transaction, after our code has run.
}];

[databaseConnection readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){

    BOOL iSee = [transaction hasObjectForKey:avatarId inCollection:@"avatars"];
    // iSee == NO
    // Because the avatar was deleted in accordance with the nodeDeleteRules of the edge.
}];
```

This optimization allows the extension to optimize cache access, and also allows it to skip deletion attempts on objects that you manually delete. For example, if you manually delete both the player and related avatar, the extension will see this, and then knows it only needs to remove the edge from the database.

However, you can manually invoke the 'flush' method to force the extension to run all its processing code. This may be useful when testing to ensure everything is getting deleted properly.

```objective-c
[databaseConnection readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){
    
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
[databaseConnection readWriteWithTransaction:^(YapDatabaseReadWriteTransaction *transaction){
    
    // Add the player to the database
    [transaction setObject:player forKey:player.playerId inCollection:@"players"];
    
    // At the point that we add the object to the database above,
    // the relationships extension will automatically query the player object for its edges.
    // Now, at this point, it will return an edge that points to the avatar.
    // But we haven't added the avatar to the database yet. Is that OK?
    // The answer is YES. Because the extension will wait until our transaction completes before
    // requiring the edge node actually exists.
    // So as long as we also add the avatar during this transaction, everything works fine.
    
    [transaction setObject:avatar forKey:avatarId inCollection:@"avatars"];
}];
```

<a name="notes"/>

## Notes
* You must register the relationship extension to use any of this functionality. This can be done once after creating the database:
```
[database registerExtension:[YapDatabaseRelationship new] withName:@"relationships"];
```