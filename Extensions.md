### The following article applies to version 2.0+

YapDatabase supports extensions. An extension provides additional functionality beyond that provided by the key/value API.

YapDatabase ships with several useful extensions, and you can write your own as well. The following extensions are currently planned:

* Views
* Secondary Indexes
* Full Text Search
* R-Tree's

### Overview

Extensions work rather seamlessly as they were designed to match the existing architecture of YapDatabase.

The architecture was designed around 3 core principles:
- Automatic
- Transactional
- Persistent 

### Automatic

One of the best features of extensions is that they automatically update themselves. Let's look at a concrete example. First, this is what your code looks like before you start using extensions:

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){
    // without extensions:
    [transaction setObject:myObject forKey:@"abc123"];
}];
```
And this is what your code looks like after you start using extensions:
```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){
    // with extensions:
    [transaction setObject:myObject forKey:@"abc123"];
    // nothing else to do...
    // the extensions are automatically notified of the change,
    // and automatically updated.
}];
```
As you can see, there are no differences. So if you already have a bunch of code, you don't have to worry about making a ton of changes throughout your application.

Once you register an extension, it is automatically forwarded any changes you make to the database. Essentially, there are internal "hook" methods that extensions implement. These hook methods correspond to the existing read-write API. So, from the example above, a call to ```setObject:forKey:``` is automatically forwarded to all registered extensions. This allows extensions to automatically keep their data up-to-date.

### Transactional

The transaction is a core component of YapDatabase. As such, extensions are fully integrated into the transactional architecture.

That is, if you start a read-only transaction, you know you have a "snapshot-in-time" of the database at that moment. The data will not change during your transaction, even if a background thread is making changes. This is the power of transactions. And extensions work the same way.

In fact, you access your extension(s) in the exact same way you're used to accessing the database: through a transaction

```objective-c
[databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){

    topUsaSale = [[transaction ext:@"sales"] objectAtIndex:0 inGroup:@"usa"];
}];
```

The same goes for read-write transactions. So if you make changes to the database, you know those changes, and any changes that may have automatically occurred to extensions, are all part of the atomic read-write transaction.

So extensions are transactional and atomic, just like the database is.

### Persistent

Extensions have full access to the sqlite internals. So an extension may create it's own sqlite table(s). Or perhaps it uses an existing sqlite module (which may in turn create its own virtual table).

The point is this: The data that an extension writes to the database is persistent, just like the rest of the key/value API.

So an extension doesn't have to re-create its data on every app launch (assuming you don't change its configuration). It may simply read from its existing internal sqlite table.

_Note: Its also legal to create extensions that reside fully in memory. It all depends on what the extension is trying to achieve._


***

### Registration

Extensions are completely optional. You can use zero, or one, or multiple extensions. You can even use multiple instances of the same extension class. It's all up to you.

In order to use an extension, you must go through the registration process. Here's how it works.

1. Create an instance of your extension (configured however you like).

    ```objective-c
    YapDatabaseView *salesView = [[YapDatabaseView alloc] initWith...];
    ```

2. Register the extension instance with the database. When you do this, you choose a name for the extension instance. This name can be whatever you want. (Recall that it's possible to register multiple instances of the same extension class.)

    ```objective-c
    [database registerExtension:salesView withName:@"sales"];
    ```

3. Once registered, the extension can be accessed from within any transaction by simply using the registered name.

    ```objective-c
    [databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){
    
        topUsaSale = [[transaction ext:@"sales"] objectAtIndex:0 inGroup:@"usa"];
    }];
    ```

As you can imagine, each extension provides a number of new API's that allow you to interact with it. The YapDatabaseView extension (in the example above) provides a persistent "view" of the data. That is, imagine a SQL query which does something like:

```
SELECT ... FROM database
WHERE (filtering criteria...)
GROUP BY (grouping criteria...)
ORDER BY (sorting criteria...)
```

You provide the filtering, grouping and sorting criteria to the view, and it handles all the rest. It automatically updates itself when you make changes to the database. And it tells you exactly what changes occurred within the view (such as index 5 moved to index 3).

### Re-Registration

Registering your extension(s) is something you do everytime you initialize the database. If you haven't made any changes to the configuration of the extension since last app run, then the extension will register very quickly.

If you have made changes to the configuration of the extension, then it may need to update itself. For example, say you have a view, and you've decided to change the sorting criteria. So you make the appropriate changes to the view configuration, and relaunch the app.

(More details on configuring and updating views are available on the [[Views]] page.)

The view will see that you've made changes to the sorting criteria, and it will go about updating itself. As such, you may want to use an async registration so it doesn't slow down your app launch:

```objective-c
[database asyncRegisterExtension:salesView withName:@"sales" completionBlock:^(BOOL ready){

    NSLog(@"The 'sales' view is updated, and ready for use, using the updated sorting criteria.");
}];
```

### Internals