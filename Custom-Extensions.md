_It's extensible._

The key/value architecture of YapDatabase is just the foundation for an advanced plugin system. These plugins are called "extensions". YapDatabase ships with a number of helpful extensions. And, naturally, you can write your own.


### Overview

Extensions are integrated deep into the architecture:

- they have access to sqlite internals
- they can create their own dedicated sqlite tables
- they take part in transactions
- they implement hook methods which are called whenever items are inserted, modified, removed, etc

In order to implement your own custom extension, you'll be overriding 3 base classes:

- [YapDatabaseExtension](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/Extensions/Protocol/YapDatabaseExtension.m)
- [YapDatabaseExtensionConnection](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/Extensions/Protocol/YapDatabaseExtensionConnection.m)
- [YapDatabaseExtensionTransaction](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/Extensions/Protocol/YapDatabaseExtensionTransaction.m)

All the methods that you need to override are private / internal. So they are listed & documented in the implementation files (.m not .h).

### Hooks

The "meat & potatoes" of extensions are the hook methods. So it's instructive to start by listing & discussing these methods first, and then building up on top of this foundation.

If you consider the key/value nature of YapDatabase, the ReadWrite API is rather sparse. There is a method to set/update an object ([transaction setObject:forKey:inCollection:]). And a few methods to remove objects (such as [transaction removeObjectForKey:inCollection:]). And that's mostly it. This simplicity makes YapDatabase easy to use, and also simplifies life for the extension developer.

So let's start with the 2 most basic hook methods:

```objective-c
/**
 * YapDatabaseReadWriteTransaction Hook, invoked post-op.
 * Corresponds to [transaction setObject:object forKey:key inCollection:collection] &
 *                [transaction setObject:object forKey:key inCollection:collection withMetadata:metadata]
 * where the object is being inserted (value for collection/key does NOT exist at the moment this method is called).
**/
- (void)handleInsertObject:(id)object
          forCollectionKey:(YapCollectionKey *)collectionKey
              withMetadata:(id)metadata
                     rowid:(int64_t)rowid;

/**
 * YapDatabaseReadWriteTransaction Hook, invoked post-op.
 * Corresponds to [transaction setObject:object forKey:key inCollection:collection] &
 *                [transaction setObject:object forKey:key inCollection:collection withMetadata:metadata]
 * where the object is being updated (value for collection/key DOES exist, and is being updated/changed).
**/
- (void)handleUpdateObject:(id)object
          forCollectionKey:(YapCollectionKey *)collectionKey
              withMetadata:(id)metadata
                     rowid:(int64_t)rowid;
```

These 2 methods are defined for [YapDatabaseExtensionTransaction](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/Extensions/Protocol/YapDatabaseExtensionTransaction.m), and you'll need to override them in your subclass. You'll notice that the hook methods pass you a bit of information that was discovered as the core layer was performing the operation. That is, whether or not this is an insert or an update. Your extension class may be able to take advantage of this knowledge, and optimize around it.

You'll also notice that the extension methods are passed a [YapCollectionKey](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/Utilities/YapCollectionKey.h) tuple object, and a rowid.

The YapCollectionKey class is a simple tuple class, and is used heavily within the YapDatabase internals. In particular, YapCollectionKey instances are used as the 'key' for the [cache](https://github.com/yaptv/YapDatabase/wiki/Cache). So it ends up being much faster (and simpler) to pass around these immutable tuples, verses separate collection & key strings.

The rowid is the primary key of the row within sqlite. That is, if you inspect the 'database' table within the sqlite file, you'll see there is an INTEGER PRIMARY KEY rowid. There are a few implications to understand here (if you're not already familiar with sqlite):
- the rowid will never change (even if you vacuum the database)
- the rowid can be used to fetch all other information (including collection, key, object & metadata)
- its faster to fetch information from the database using the rowid, vs using just the collection/key

Basically, the collection/key is external facing information. But the rowid is what should be used internally. Thus, for developing extensions, you should likely be storing rowid's. Not only are they smaller (int64_t vs long string pairs), but they're faster.

Additionally, there are a LOT of heavily optimized methods that accept a rowid parameter. These were designed for internal use (which includes extensions). They're listed in [YapDatabaseInternal.h](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/Internal/YapDatabasePrivate.h). Here's a small sample. See the header for the full list.

```objective-c
- (YapCollectionKey *)collectionKeyForRowid:(int64_t)rowid;

- (BOOL)getCollectionKey:(YapCollectionKey **)collectionKeyPtr object:(id *)objectPtr forRowid:(int64_t)rowid;
- (BOOL)getCollectionKey:(YapCollectionKey **)collectionKeyPtr metadata:(id *)metadataPtr forRowid:(int64_t)rowid;

- (BOOL)getCollectionKey:(YapCollectionKey **)collectionKeyPtr
				  object:(id *)objectPtr
				metadata:(id *)metadataPtr
				forRowid:(int64_t)rowid;

- (BOOL)hasRowid:(int64_t)rowid;

- (BOOL)getObject:(id *)objectPtr
		 metadata:(id *)metadataPtr
 forCollectionKey:(YapCollectionKey *)collectionKey
		withRowid:(int64_t)rowid;

- (void)_enumerateKeysInCollection:(NSString *)collection
                        usingBlock:(void (^)(int64_t rowid, NSString *key, BOOL *stop))block;

// Many more methods like this...
```

There is one last thing I want to say about rowids before moving on. Often times rowids are being used as a local cache for data coming from the server. And naturally, the collection/key values are coming from the server as well. This sometimes leads developers to think that they cannot use rowids, and instead they need to be storing the collection/key tuples in their extension. _"But the rowids are different on each device. So yeah, I think I need to store the collection/key..."_ This is incorrect thinking. It does not matter what the actual value of the rowid is. Think of it, instead, as a "pointer" to the row that contains the collection/key (and object & metadata). So it doesn't matter if the rowid is 55 on your iPhone, and 66 on your iPad. Both point to the row with "foo/bar".

Rowids serve two very important purposes for extensions:
- They minimize data duplication. Rather than storing long collection/key string tuples throughout the entire database, we can instead store int64_t rowids. Which results in smaller database files.
- They help optimize sqlite operations. Because sqlite internally uses int64_t rowid values, we can make use of this with optimizations such as "INTEGER PRIMARY KEY".

### Lifecycle

If you're familiar with the general YapDatabase architecture, then the 3 extension classes should be familiar as well. 