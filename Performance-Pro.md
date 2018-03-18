Ready to take your game to the next level? Read on.

-   [Sharing the UI databaseConnection](#sharing_the_ui_databaseconnection)
-   [Optimizing batch inserts](#optimizing_batch_inserts)

***
<a name="sharing_the_ui_databaseconnection"/>

### Sharing the UI databaseConnection

In the [Performance Primer](https://github.com/yaptv/YapDatabase/wiki/Performance-Primer#connections--cost) article we learned:

- Database connections aren't free.
- You should consider connections to be relatively heavy weight objects.
- You get a lot of bang for your buck if you recycle your connections.

However, all the wiki articles continually demonstrate one database connection per viewController... This may be fine if there are only a small number of viewControllers in the app. But what about larger apps? What about when the number of viewControllers gets bigger?

The articles are this way for the sake of simplicity. (learning is a process, take one step at a time) But now that you've made it to the Performance Pro article, you're ready to contemplate an alternative technique.

There are a couple downfalls to the one-databaseConnection-per-viewController technique. Recall that every databaseConnection maintains its own cache. The cache is a wonderful performance boost. Not only does it cut down on disk IO, it also allows you to skip the overhead of deserializing your objects. Now imagine that you bring up a tableViewController which is backed by data from the database. The tableViewController uses its own separate databaseConnection. The first time you bring it up you'll fetch a bunch of rows from the database, and the databaseConnection will handily cache them for you. Then you hit the back button in the navigation bar, and the tableViewController and databaseConnection are deallocated. Then you bring up the same tableViewController again... (this is a common pattern in many apps) The tableViewController will create a new databaseConnection, and will have to fetch all those items from disk, and deserialize them again. The database may be so fast that you don't even notice. But it would certainly be a lot more efficient if the same databaseConnection was still around, and we could take advantage of the existing cache.

In addition to this, the "flow" from viewController to viewController within an app is usually related. For example, the user is scrolling around in a tableView, and taps a cell. Whatever that cell was displaying is likely related to the viewController that is about to be displayed. And thus there is a high likelihood that something the new viewController needs is already in the cache.

Thus you can get a nice little performance boost by sharing the same databaseConnection between your viewControllers. In fact, this is recommended if your app has a significant number of concurrently running viewControllers.

It's fairly easy to switch to a shared uiDatabaseConnection setup. The only hurdle is listening for YapDatabaseModifiedNotifications.

_What's the issue exactly?_

Recall from [LongLivedReadTransactions](https://github.com/yaptv/YapDatabase/wiki/LongLivedReadTransactions) that YapDatabase uses the notion of "snapshots" to move from one commit to the next. That is, when you first launch your app, the database is at snapshot 0. And then every-time you issue a read-write transaction (that actually makes changes), the snapshot is incremented. Inspecting the snapshot is actually a handy tool, both for debugging & general understanding. For example:

```objective-c
- (void)yapDatabaseModified:(NSNotification *)notification
{
    NSLog(@"uiConnection.snapshot (old): %llu", self.uiConnection.snapshot);
    NSArray *notifications = [self.uiConnection beginLongLivedReadTransaction];
    NSLog(@"uiConnection.snapshot (new): %llu", self.uiConnection.snapshot);

    // ...
}
```

When this code runs you'll see output kinda like this:

    ViewControllerA - uiConnection.snapshot (old): 5
    ViewControllerA - uiConnection.snapshot (new): 6

Most of the time you'll jump 1 commit/snapshot. But you may also jump zero. Or multiple. Which is why the beginLongLivedReadTransaction method returns an array. The array contains each change-set for each commit that you jumped.

So if you moved from snapshot 5 to 6, then the array will have 1 item. And if you moved from snapshot 5 to 8, then the array will have 3 items.

But what if you're sharing the same uiDatabaseConnection between two viewControllers? Just take a look at the output, and you'll quickly see the problem:

    ViewControllerA - yapDatabaseModified method invoked due to notification
    ViewControllerA - uiConnection.snapshot (old): 5
    ViewControllerA - uiConnection.snapshot (new): 6
    ViewControllerB - yapDatabaseModified method invoked due to notification
    ViewControllerB - uiConnection.snapshot (old): 6
    ViewControllerB - uiConnection.snapshot (new): 6

In other words, the first viewController that processes the yapDatabaseModified notification is going to move the connection to the latest snapshot. And it will get the proper array of notifications. But then all the other viewControllers will be left out in the cold. They won't get the proper array of notifications. And you'll quickly run into problems.

So the question is:
Who is in charge of updating the shared uiDatabaseConnection, and how is this managed between all the viewControllers?

The following sample code demonstrates how to achieve this:

```objective-c
extern NSString *const UIDatabaseConnectionWillUpdateNotification;
extern NSString *const UIDatabaseConnectionDidUpdateNotification;

@interface AppDelegateOrDatabaseManagerOrWhatever : NSObject

// The database
@property (nonatomic, strong, readonly) YapDatabase *database;

// The UI connection is for read-only transactions, and is reserved for use EXCLUSIVELY on the MAIN THREAD.
@property (nonatomic, strong, readonly) YapDatabaseConnection *uiDatabaseConnection;

// Handy for those one-off read-write transactions
@property (nonatomic, strong, readonly) YapDatabaseConnection *rwDatabaseConnection;

@end
```

```objective-c
NSString *const UIDatabaseConnectionWillUpdateNotification = @"UIDatabaseConnectionWillUpdateNotification";
NSString *const UIDatabaseConnectionDidUpdateNotification = @"UIDatabaseConnectionDidUpdateNotification";

@implementation AppDelegateOrDatabaseManagerOrWhatever

@synthesize database = database;
@synthesize uiDatabaseConnection = uiDatabaseConnection;
@synthesize rwDatabaseConnection = rwDatabaseConnection;

- (YapDatabaseConnection *)uiDatabaseConnection
{
    NSAssert([NSThread isMainThread], @"Can't use the uiDatabaseConnection outside the main thread");

    return uiDatabaseConnection;
}

- (void)setupDatabase
{
    // Create and configure the database

    database = [[YapDatabase alloc] init...

    // Create connections

    uiDatabaseConnection = [database newConnection];
    uiDatabaseConnection.objectCacheLimit = 500;
    uiDatabaseConnection.metadataCacheLimit = 500;
    uiDatabaseConnection.name = @"uiDatabaseConnection";
	
    rwDatabaseConnection = [database newConnection];
    rwDatabaseConnection.objectCacheLimit = 200;
    rwDatabaseConnection.metadataCacheLimit = 200;
    rwDatabaseConnection.name = @"rwDatabaseConnection";

    // Setup extensions...

    // Start the longLivedReadTransaction on the UI connection.

    [uiDatabaseConnection enableExceptionsForImplicitlyEndingLongLivedReadTransaction];
    [uiDatabaseConnection beginLongLivedReadTransaction];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(yapDatabaseModified:)
                                                 name:YapDatabaseModifiedNotification
                                               object:database];
}

- (void)yapDatabaseModified:(NSNotification *)ignored
{
    // Notify observers we're about to update the database connection

    [[NSNotificationCenter defaultCenter] postNotificationName:UIDatabaseConnectionWillUpdateNotification object:self];

    // Move uiDatabaseConnection to the latest commit.
    // Do so atomically, and fetch all the notifications for each commit we jump.

    NSArray *notifications = [uiDatabaseConnection beginLongLivedReadTransaction];

    // Notify observers that the uiDatabaseConnection was updated

    NSDictionary *userInfo = @{ @"notifications": notifications };
    [[NSNotificationCenter defaultCenter] postNotificationName:UIDatabaseConnectionDidUpdateNotification
                                                        object:self
                                                      userInfo:userInfo];
}

@end
```

So the idea here is that each viewController will simply use this uiDatabaseConnection rather than create its own. And instead of listening for YapDatabaseModifiedNotification's, the viewController will instead listen for UIDatabaseConnectionDidUpdateNotification's. (It can also listen for UIDatabaseConnectionWillUpdateNotification's if it needs to do anything special *before* the uiDatabaseConnection jumps commits. For example, if it wants to fetch a list of all database items that were being displayed in the tableView before the update occurred.)

Example code for a viewController:

```objective-c
@implementation MyViewController
{
    YapDatabaseConnection *uiDatabaseConnection;
}

- (void)viewDidLoad
{
    uiDatabaseConnection = MyAppDelegate.uiDatabaseConnection;
    
    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(databaseConnectionDidUpdate:)
                                                 name:UIDatabaseConnectionDidUpdateNotification
                                               object:nil];

    // ...
}

- (void)databaseConnectionDidUpdate:(NSNotification *)notification
{
    NSArray *notifications = [notification.userInfo objectForKey:@"notifications"];
    
    // update UI (if needed) ...
}

@end
```

***
<a name="optimizing_batch_inserts"/>

### Optimizing batch inserts

Say you have 10,000 items you want to insert into the database. Further, you have a YapDatabaseView that is going to be sorting these items. Understanding how the View interacts with the Cache can have a significant impact upon the total insertion time.

If you're coming from Core Data, you should know about faulting. That is, when an object isn't actually in memory, and needs to be fetched from disk. Now imagine you want to sort 10,000 objects, but you're only allowed to store 500 in memory at any 1 time...

Now let us imagine 2 scenarios:

1. Inserting 10,000 items that are pre-sorted. (E.g. the order we insert them matches their order in the YapDatabaseView.)
2. Inserting 10,000 items that are completely unordered. (E.g. order is random according to YapDatabaseView.)

For scenario #1 you won't encounter any performance issues thanks to an optimization within YapDatabaseView. It's very common to always insert objects at either the "beginning" or "end" of a YapDatabaseView. (This is especially common when sorting items by date.) So YapDatabaseView remembers if the last insert ended up at the "beginning" or "end" of the view. And, if so, then it will quickly perform a comparison with either the first or last item in the view.

Thus, for scenario #1, the inserts will occur with very little overhead. The YapDatabaseView will only need to perform a single comparison. And further, the object to compare with should be available in the cache.

So, to optimize performance, you should perform batch inserts "in order" (according to your YapDatabaseView) whenever possible. Often times this isn't something that most people have to think about. That is, if they have a big batch of data to insert into the database, it's highly likely the batch is already sorted. For example, it's something they fetched from a server, and it's already sorted by date.

For scenario #2, it's a bit more work. You want to insert & sort 10,000 objects (sorted randomly), but the cache is configured to only allow 500 items in memory at any 1 time. What's going to happen here is a LOT of faulting as the YapDatabaseView attempts to properly sort each inserted object. Simply put, the cache size is inadequate for the task.

To solve this problem, we can take advantage YapDatabase's fine grained control over the cache size. You can even change the cache size on-the-fly, within a transaction. So if you're going to do a big batch insert of randomly ordered items, while using a view, it's easy to temporarily increase the cache size. This will give YapDatabaseView a performance boost for its sorting task. Here's how:

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction) {

    // Our 'people' array is randomly sorted, and bigger than our cache size.
    // So, to avoid lots of 'faulting' during the sorting of each person,
    // we temporarily increase the cache size.

    NSUInteger originalObjectCacheLimit = databaseConnection.objectCacheLimit;
    databaseConnection.objectCacheLimit = [people count];

    [people enumerateObjectsUsingBlock:^(id person, NSUInteger idx, BOOL *stop) {

        // Insert person...
    }];

    databaseConnection.objectCacheLimit = originalObjectCacheLimit;
}];
```

Keep in mind that there is a trade-off here concerning speed vs memory consumption. If you have a really really big array, and you're developing for a platform with very limited resources (such as a watch), you may want to set an upper-limit on the size of the cache. 

***

Hungry for more performance tips? Check out the [Object Policy](https://github.com/yaptv/YapDatabase/wiki/Object-Policy) article to learn how to reduce disk IO and memory consumption.