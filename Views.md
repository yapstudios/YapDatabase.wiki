### The following article applies to version 2.0+

_There's an extension for that._

Most of us are used to "regular" databases. That is, we're used to tables, columns, indexes, and SQL queries. Which explains the general reaction when we hear the term "key-value database":

> But I can't use that! I need my SQL queries. Because I need to sort my data for display in a table view.

Relax. YapDatabase has you covered.

### What are views?

Imagine you want to display your data in a table. How would you go about it? You would start by answering the following questions:

- Do you want to display all your data, or just a subset of it?
- Do you want to group it into sections?
- How do you want to sort the objects?

In SQL this translates into:
- WHERE ...     (filter)
- GROUP BY ...  (group)
- ORDER BY ...  (sort)

A view provides the same functionality. In fact, **the term "view" is meant to describe a particular way of "viewing" your data**.

When you create a view you start by answering the 3 questions above. But you don't do so with an esoteric SQL query string. It's even easier. You simply provide a block of code.

_Code ?!? Like I can use regular old objective-c code ?!?_

Yup. For example, the sorting block is kinda like writing a compare method. It's both easy and powerful because you have access to any code you need. (So if you've ever wanted to sort strings using Apple's localized string compare methods, then you're in luck.) More on this in a moment.

**A view is also persistent.**

You set it up once and you're done. **Any modifications to the database are automatically handled by the view.** That is, you can modify the database just as you always have, and the view will automatically update itself according to the changes you make (insertions, deletions, updates, etc).

If you're familiar with Core Data, then you can also think of a view like a NSFetchedResultsController. And in fact a view also has a notification mechanism that tells you when something changed, and exactly what indexes were added, deleted, moved, etc.

### Initializing a view

As mentioned above, there are 3 questions you need to answer when creating a view. These translate into 2 separate blocks of code that answer these questions:

1. filter & group block
2. sort block

Let's start with block number 1. **The "grouping" block:**

```objective-c
groupingBlock = ^NSString *(NSString *key, id object, id metadata){

    // The parameters to the block come from a row in the database.
    // You can inspect the parameters, and determine if the row is included in the view.
    // And if so, you can decide which "group" it belongs to.

    if ([object isKindOfClass:[BNBook class]])
        return @"books";
    if ([object isKindOfClass:[BNMagazine class]])
        return @"magazines";

    return nil; // exclude from view
};
```

When you add or update rows in the database the view automatically invokes the grouping block. As you can see, the grouping block is being passed the information from the row. Your grouping block can then inspect the row and determine if it should be a part of the view. If not, your grouping block simply returns 'nil' and the object is excluded from the view (removing it if needed).

Otherwise your grouping block returns a group, which can be any string you want. Once the view knows what group the row belongs to, it then needs to determine the index/position of the row within the group.

This is where block number 2 comes in. **The "sorting" block:**

```objective-c
sortingBlock = ^(NSString *group, NSString *key1, id obj1, id meta1, NSString *key2, id obj2, id meta2){

    // The "group" parameter comes from your grouping block.
    // The other parameters are from 2 different rows,
    // both of which are part of the given "group".
    // 
    // Simply compare the 2 rows however you want,
    // and return a NSComparisonResult, just like a compare method.

    if ([group isEqualToString:@"books"])
        return [obj1 compareBookByTitleThenAuthor:obj2];
    else
        return [obj1 compareMagazineByMonthThenTitle:obj2];
};
```

With the sorting block, the view can easily compare a new or updated row with existing rows in the same group. And thus the view will efficiently update itself whenever need be.

### Understanding Views

As you can see, it's fairly straightforward to create the blocks a view needs. But you might still be a little confused about views. _How do they work? What are they doing internally?_

**A view simply stores an ordered array of keys.**

It's pretty much that simple. In fact, you can conceptualize a view as a dictionary, where the keys are the groups you specified, and the values are ordered arrays of keys. For example:

```
// Conceptualize a view like this NSDictionary:
@{
    @"books"     : @[ @"key24", @"key7", @"key11", @"key92", @"key15" ],
    @"magazines" : @[ @"key60", @"key49", @"key82" ]
};
```

In reality, it's a bit more complicated. The view needs to store the ordered array of keys to the database, and it needs to do so efficiently. So it splits up the array into pages. It also has an efficient mechanism to figure out if a given key is part of a group...

But if you think about a view like the dictionary above, you get the idea.

### Initialization Tips

Now let's take a look at the init method for YapDatabaseView.

```objective-c
@interface YapDatabaseView : YapAbstractDatabaseExtension

- (id)initWithGroupingBlock:(YapDatabaseViewGroupingBlock)groupingBlock
          groupingBlockType:(YapDatabaseViewBlockType)groupingBlockType
               sortingBlock:(YapDatabaseViewSortingBlock)sortingBlock
           sortingBlockType:(YapDatabaseViewBlockType)sortingBlockType;

// ...
```

You already know about the groupingBlock. And you know about the sortingBlock. But what are those types?

It all has to do with optimizations. Let's take another look at that sorting block:

```objective-c
sortingBlock = ^(NSString *group, NSString *key1, id obj1, id meta1, NSString *key2, id obj2, id meta2){

    if ([group isEqualToString:@"books"])
        return [obj1 compareBookByTitleThenAuthor:obj2];
    else
        return [obj1 compareMagazineByMonthThenTitle:obj2];
};
```

You'll notice that the sorting block doesn't inspect the metadata. Sorting is entirely dependent on the object. So what happens if we make a change to the metadata for a particular key, but we don't change the object? Will the view have to go through the trouble of re-checking the index of the key, and invoking our sorting block needlessly?

In this case, the answer is YES. But we can fix that. We can simply change the parameters to our sorting block, and thus we can inform the view that metadata doesn't impact sorting:

```objective-c
sortingBlock = ^(NSString *group, NSString *key1, id obj1, NSString *key2, id obj2){

    if ([group isEqualToString:@"books"])
        return [obj1 compareBookByTitleThenAuthor:obj2];
    else
        return [obj1 compareMagazineByMonthThenTitle:obj2];
};
```

And voilà! The view can now make various optimizations since it knows that metadata doesn't affect the sort order. In fact, you could make the exact same change to the grouping block. And this brings us to the different types of blocks that you can use. They are defined in the YapDatabaseView header file as follows:

```objective-c
typedef NSString* (^YapDatabaseViewGroupingWithKeyBlock)(NSString *key);
typedef NSString* (^YapDatabaseViewGroupingWithObjectBlock)(NSString *key, id object);
typedef NSString* (^YapDatabaseViewGroupingWithMetadataBlock)(NSString *key, id metadata);
typedef NSString* (^YapDatabaseViewGroupingWithRowBlock)(NSString *key, id object, id metadata);

typedef NSComparisonResult (^YapDatabaseViewSortingWithKeyBlock) \
                 (NSString *group, NSString *key1, NSString *key2);
typedef NSComparisonResult (^YapDatabaseViewSortingWithObjectBlock) \
                 (NSString *group, NSString *key1, id object1, NSString *key2, id object2);
typedef NSComparisonResult (^YapDatabaseViewSortingWithMetadataBlock) \
                 (NSString *group, NSString *key1, id metadata, NSString *key2, id metadata2);
typedef NSComparisonResult (^YapDatabaseViewSortingWithRowBlock) \
                 (NSString *group, NSString *key1, id object1, id metadata1, NSString *key2, id object2, id metadata2);
```

As you can see there are a number of options. The type parameters are also defined in the YapDatabaseView header file:

```objective-c
typedef enum {
	YapDatabaseViewBlockTypeWithKey,
	YapDatabaseViewBlockTypeWithObject,
	YapDatabaseViewBlockTypeWithMetadata,
	YapDatabaseViewBlockTypeWithRow
} YapDatabaseViewBlockType;
```

Simply pass the type enum that matches the block you're passing.

> Why can't the view simply inspect the block I pass and infer the type?
>
> Sadly, there is no public API to extract the number or type of parameters for a given block. This is unfortunate. Especially because the tools exist to do similar tasks for objective-c methods.
>
> However, even if this were fixed, there would still be complications between YapDatabaseViewBlockTypeWithObject vs YapDatabaseViewBlockTypeWithMetadata, as these two blocks have the same number and type of parameters.

### Full init example

We have everything we need to code the full initialization process.

```objective-c
YapDatabaseViewBlockType groupingBlockType;
YapDatabaseViewGroupingWithKeyBlock groupingBlock;

YapDatabaseViewBlockType sortingBlockType;
YapDatabaseViewSortingWithObjectBlock sortingBlock;

groupingBlockType = YapDatabaseViewBlockTypeWithObject;
groupingBlock = ^NSString *(NSString *key, id object){

    if ([object isKindOfClass:[BNBook class]])
        return @"books";
    if ([object isKindOfClass:[BNMagazine class]])
        return @"magazines";

    return nil; // exclude from view
};

sortingBlockType = YapDatabaseViewBlockTypeWithObject;
sortingBlock = ^(NSString *group, NSString *key1, id obj1, NSString *key2, id obj2){

    if ([group isEqualToString:@"books"])
        return [obj1 compareBookByTitleThenAuthor:obj2];
    else
        return [obj1 compareMagazineByMonthThenTitle:obj2];
};

YapDatabaseView *databaseView =
    [[YapDatabaseView alloc] initWithGroupingBlock:groupingBlock
                                 groupingBlockType:groupingBlockType
                                      sortingBlock:sortingBlock
                                  sortingBlockType:sortingBlockType];
```

Now that we have a view instance, it's time to plug it into the database system.

### Registering a view

A view is an extension to YapDatabase. In fact, it is one of several standard extensions that ship with YapDatabase. You are even free to create your own.

Extensions are completely optional. You can use zero of them, or multiples of them. You can even create multiple views.

For example, you might use one view to order books based on a standard sorting scheme. While another view is used exclusively for sorting the best sellers in order of popularity. So a particular book might show up in both views.

The next step after creating an instance of a view (as we did above), is to "register" it with the database. Once registered, the extension becomes a part of the database, and it can automatically update itself. Plus we can query it to get information.

There is a full wiki article that discusses [[Extensions]] if you want more information. In this article, we're just going to briefly review the registration process in order to continue our discussion on views.

The registration process is fairly simple. It uses a simple naming convention:

```objective-c
[database registerExtension:databaseView withName:@"order"];
```

As mentioned above, you might actually use multiple view instances. To do this you'd simply use a different name during the registration process:

```objective-c
[database registerExtension:anotherDatabaseView withName:@"best-sellers"];
```

### Automatic, Transactional & Persistent

All extensions, including views, share 3 core principles.

First, **a view updates itself automatically**. Let's look at a concrete example:

This is what your code looks like before you start using extensions:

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

Extensions work seamlessly behind the scenes. Once an instance of an extension is plugged into the database, it takes part in the transactions. So you can query an extension directly for information. Plus an extension is inherently part of a readwrite transaction, without you having to do anything special. Anytime you make changes to the database, all active extensions are automatically notified of the change you made. This is how views can automatically update themselves. When you invoke ``setObject:forKey:``, the view is automatically invoked with the change so that it may update itself.

This also means that **all transaction rules that apply to the database also apply to a view**. As you already know, a read-only transaction gives you a snapshot-in-time of the database. From within the transaction, the database is immutable, and won't change even if another connection is making changes. The same rules apply to a view. Similarly, you know that a read-write transaction is atomic. Again, this applies to views as well. Changes that you make affect the database and views in one atomic operation.

Finally, **views are persistent**. They store the groups and the sorted array(s) of keys to an internal sqlite table. So when you re-launch the app, the view is immediately ready to go as the keys are already grouped and sorted.

### Accessing a view

Once registered, **a view can be accessed from within any transaction by simply using the registered name**.

```objective-c
[databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){

    objectForRow = [[transaction ext:@"order"] objectAtIndex:indexPath.row inGroup:@"books"];
}];
```

As you may imagine, there's a large API for working with views. Here's a small sample from YapDatabaseViewTransaction.h :

```objective-c
- (NSUInteger)numberOfGroups;
- (NSArray *)allGroups;

- (NSUInteger)numberOfKeysInGroup:(NSString *)group;
- (NSUInteger)numberOfKeysInAllGroups;

- (NSString *)keyAtIndex:(NSUInteger)index inGroup:(NSString *)group;

- (NSString *)firstKeyInGroup:(NSString *)group;
- (NSString *)lastKeyInGroup:(NSString *)group;

- (NSString *)groupForKey:(NSString *)key;
- (BOOL)getGroup:(NSString **)groupPtr index:(NSUInteger *)indexPtr forKey:(NSString *)key;

- (void)enumerateKeysInGroup:(NSString *)group
                  usingBlock:(void (^)(NSString *key, NSUInteger index, BOOL *stop))block;

- (id)objectAtIndex:(NSUInteger)index inGroup:(NSString *)group;
```

For the full API, please see the relevant header page:
* [YapDatabaseViewTransaction.h](https://github.com/yaptv/YapDatabase/blob/2.0/YapDatabase/Extensions/View/Key-Value/YapDatabaseViewTransaction.h)
* [YapCollectionsDatabaseViewTransaction.h](https://github.com/yaptv/YapDatabase/blob/2.0/YapDatabase/Extensions/View/Collection-Key-Value/YapCollectionsDatabaseViewTransaction.h)

### Animating updates in TableViews & CollectionViews