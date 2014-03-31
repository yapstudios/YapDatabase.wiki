Ready to take your game to the next level? Read on.

***
### Optimizing batch inserts

Say you have 10,000 items you want to insert into the database. Further, you have a YapDatabaseView that is going to be sorting these items. Understanding how the View interacts with the Cache can have a significant impact upon the total insertion time.

If you're coming from Core Data, you know about faulting. That is, when an object isn't actually in memory, and needs to be fetched from disk. Now imagine you want to sort 10,000 objects, but you're only allowed to store 500 in memory at any 1 time... This is what will happen with the View if you batch insert 10,000 items, but have the objectCacheSize set at 500. Especially if the items are given to the database in a random order, which means the view has a lot of sorting to do. But in doing so it will keep "faulting", because the cache size is inadequate for the task.

One of the nice things about YapDatabase is that it gives you fine grained control over the cache size. You can even change the cache size on-the-fly, within a transaction. So if you're going to do a big batch insert, while using a view, it's easy to temporarily increase the cache size. (And you'll get a performance boost too.) Here's how:

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction) {

    NSUInteger originalObjectCacheLimit = databaseConnection.objectCacheLimit;
    databaseConnection.objectCacheLimit = [people count];

    [people enumerateObjectsUsingBlock:^(id person, NSUInteger idx, BOOL *stop) {

        // Insert person...
    }];

    databaseConnection.objectCacheLimit = originalObjectCacheLimit;
}];
```

***

Hungry for more performance tips? Check out the [Object Policy](https://github.com/yaptv/YapDatabase/wiki/Object-Policy) article to learn how to reduce disk IO and memory consumption.