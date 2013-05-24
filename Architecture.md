This article does a deep-dive into the architecture of YapDatabase. It applies to both YapDatabase & YapCollectionsDatabase, both of which use the same overall architecture.

### Overview

YapDatabase is built atop SQLite. It is designed from the ground up to use [Write Ahead Logging](http://www.sqlite.org/wal.html) (WAL), which is a feature added to SQLite beginning with version 3.7.0. (available on iOS since 4.3+). Here's what the SQLite documentation says about WAL:

> 1. WAL is significantly faster in most scenarios.
> 2. WAL provides more concurrency as readers do not block writers and a writer does not block readers.
>    Reading and writing can proceed concurrently.

One of the primary concerns of YapDatabase is concurrency, and this article will deal extensively with how this is achieved. Internally (at the sqlite level) concurrency uses the WAL architecture to allow read operations to execute concurrently with a write operation. The YapDatabase architecture is designed to take full advantage of this functionality.

### From the top

In order to use YapDatabase, you start by creating an instance of YapDatabase (or YapCollectionsDatabase). The API at this top level is sparse. It is by design. Just as there is only a single sqlite database file, there is only a single instance of this top level database object. You cannot create a second instance of a top level database object that refers to the same database file. (If you try, it won't work and you'll get an error. This is enforced by the internal YapDatabaseManager class.)

### Serialization & Deserialization

When you create the database instance, you specify routines (via blocks) to handle the serialization and deserialization of your objects and metadata. You specify your own routines, or you can use any of the built-in routines. You can specify separate routines for objects vs metadata (if desired).

The ability to specify your own serialization routines is part of the power and flexibility of YapDatabase. For more detailed information, see the [[Storing Objects]] wiki article.

### Connections

From the database instance you use the ```newConnection``` method to get a 'connection' to the database. This is where the concurrency comes in:

- You can have multiple connections.
- Every connection is thread-safe.
- You can have multiple read-only transactions simultaneously without blocking.
- You can have multiple read-only transactions and a single read-write transaction simultaneously without blocking.
- There can only be a single read-write transaction at a time. Read-write transactions go through a per-database serial queue.
- There can only be a single transaction per connection at a time. Transactions go through a per-connection serial queue.

In SQLite, a database connection is needed in order to do pretty much anything. That is, and instance of ```sqlite3 *```. A YapDatabaseConnection is essentially the equivalent, and in fact each connection contains such an ivar.

The YapDatabaseConnection also provides a variety of performance optimizations. To execute an SQL query, it must first be compiled into a byte-code program by SQLite. (That is, to go from a string such as "SELECT object FROM database WHERE key = ?" into a compiled statement.) This is done once by the connection (if needed), and then stored in ivars for re-use. You can find several such compiled statements by searching for ```sqlite3_stmt *```. Each such ivar is private, and has an associated internal method which transactions use to fetch that statement. Thus the statements are created on-demand, and then cached.

Additionally, YapDatabaseConnection provides its own internal cache. Caching is an extremely important performance optimization. That is, if you invoke ```objectForKey:``` multiple times with the same object, the cache can provide the result without hitting the disk or incurring the deserialization cost. (SQLite provides its own internal cache as well, which helps speed up performance when a trip to the database is needed.)

### Transactions

The transaction model is an important part of YapDatabase. SQLite itself is also [transactional](http://www.sqlite.org/transactional.html). That is, within a transaction one has a consistent view of the data. If you start a read-only transaction, then even concurrent modifications to the database by other connections won't change the consistent state of the in-progress read-only transaction.

Transactions are implemented using a block-based architecture:

```objective-c
[databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){
    // Any number of read operations permitted here
    object = [transaction objectForKey:key];
}];

[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){
    // Any number of read and/or write operations permitted here
    [transaction setObject:updatedObject forKey:key];
}];
```

As you can see, the API for actually accessing or modifying the database is within the Transaction class. Internally, the transaction object itself is extremely lightweight. It consists of primarily an internal reference to its parent connection, and it is within the connection that it stores all its state.

This architecture is optimal as transactions come and go quickly, whereas connections are generally long-lived. Furthermore it allows for separation of code. The implementation of the connection objects is focused on long-lived state and concurrency problems, whereas the implementation of the transaction object is focused database access and updates.

### Concurrency issues

One of the main problem sets that YapDatabase solves is the issue of concurrency. That is, if there are multiple connections, and any one of them may change the database, how do all the other connections ensure that their cache is consistent with what's on disk? YapDatabase solves this with the use of "snapshots & changesets".



### Why SQLite
