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

A view is also "persistent".

In SQL, you would need to setup your query, and then execute it. If you made modifications to the database, then you'd need to run your query all over again.

With views, you set it up once and you're done. Any modifications to the database are automatically handled by the view, and it updates itself.

If you're familiar with Core Data, then you can also think of a view like a NSFetchedResultsController. And in fact a view also has a notification mechanism that tells you when something changed, and exactly what indexes were added, deleted, moved, etc.

### Initializing a view

As mentioned above, there are 3 questions you need to answer when creating a view. These translate into 2 separate blocks of code that answer these questions:

1. filter & group block
2. sort block

Let's start with block number 1. **The "grouping" block:**

```objective-c
groupingBlock = ^NSString *(NSString *key, id object, id metadata){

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
sortingBlock = ^(NSString *group, NSString *key1, id obj1 id meta1, NSString *key2, id obj2, id meta2){

    if ([group isEqualToString:@"books"])
        return [obj1 compareBookByTitleThenAuthor:obj2];
    else
        return [obj1 compareMagazineByMonthThenTitle:obj2];
};
```

With the sorting block, the view can easily compare a new or updated row with existing rows in the same group. And thus the view will efficiently update itself whenever need be.

### Elementary, my dear Watson

As you can see, it's fairly straightforward to create the blocks a view needs. But you might still be a little confused about views. _How do they work? What are they doing internally?_

**A view simply stores an ordered array of keys.**

It's that simple in principle. In reality, it's a bit more complicated. The view needs to store the ordered array of keys to the database, and it needs to do so efficiently. So it splits up the array into pages, and other such little tricks. But you get the idea.

### Back to the Code

Now let's take a look at the init method for YapDatabaseView.

```objective-c
```