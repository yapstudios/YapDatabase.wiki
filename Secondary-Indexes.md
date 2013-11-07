_There's an extension for that._

A key/value database, in and off itself, is not all that flexible. There are times when you need to find items based on criteria other than the key. That's where secondary indexes come in. A secondary index gives you access to the SQL tools you're used to, allowing you to create indexes on important properties, and to query those indexes to find the item(s) you need.

## Extension options

There are multiple extensions that come with YapDatabase. It's important to understand what's available so that you can pick the best extension for the job.

- [[Views]]
- Full Text Search
- Secondary Indexes

There is some overlap in functionality between each of these extensions. For example, you could use a secondary index to index strings, and then perform searches on them. This is fine and well if you're searching for exact matches. But if you're doing google style searching for terms and such, then the full text search extension is better suited to your needs.

In a similar manner, there is overlap between views and secondary indexes. And this is important to understand:

- A view allows you to specify something similar to a SELECT clause (but with blocks), and gives you a sorted subset of your items. This makes it perfect for acting as the datasource for a table. Or any other kind of SELECT type query you need to access on a regular basis. Further, the view automatically updates as the database changes, and also pumps out change-sets which can be used to animate changes to a tableView.

- A secondary index gives you one or more indexes in SQLite, which can then be queried directly to find or enumerate matching items.

Your specific use cases will dictate which extension is a better match for your needs. Keep in mind that you can use both extensions simultaneously. In fact, you can have multiple views and multiple secondary indexes. So you can make these decisions on a per-need basis.

## Understanding extensions

Extensions work seamlessly behind the scenes. You don't have to change the way you write objects to the database. Extensions automatically take part in the transaction architecture, and automatically update themselves as you make changes to the database.

The end result is that your extensions can come and go with ease. You can change your extensions around every build-and-go as you're developing. But the objects in your database stay the same. And, just as important, the code you have that inserts, deletes & updates objects in the database can stay the same.

For a deeper understanding of the extensions architecture, see the [[Extensions]] article.

## Creating secondary indexes

The secondary index extension works by creating one or more indexes within SQLite. But one of the nice things about secondary indexes in YapDatabase is that you can create these indexes on only a subset of your data. So if you have a million items in your database, but only a thousand employee objects, you could create a secondary index on employee.salary, and only incur the overhead of an index with 1,000 entries.

The first step in creating a secondary index is to identify the properties you'd like to index. These translate into column names and column types.

```objective-c
YapDatabaseSecondaryIndexSetup *setup = [[YapDatabaseSecondaryIndexSetup alloc] init];
[setup addColumn:@"department" withType:YapDatabaseSecondaryIndexTypeText];
[setup addColumn:@"salary" withType:YapDatabaseSecondaryIndexTypeReal];
```

The column types are used to specify what type of data is being indexed. And the column names can be anything you choose.

The next step is to create a block which will extract the index information for a given row in the database.

```objective-c
YapDatabaseSecondaryIndexBlockType blockType = YapDatabaseSecondaryIndexBlockTypeWithObject;
YapDatabaseSecondaryIndexWithObjectBlock block = ^(NSMutableDictionary *dict, NSString *key, id object){

    if ([object isKindOfClass:[Employee class]])
    {
        __unsafe_unretained Employee *employee = (Employee *)object;
        
        [dict setObject:employee.department forKey:@"department"];
        [dict setObject:@(employee.salary) forKey:@"salary"];
    }
    else
    {
        // Don't need to index this item.
        // So we simply don't add anything to the dict.
    }
};
```

The first parameter to the block is a mutable dictionary. Just add the proper fields into the dictionary. In the example above, employee.department is a string. This matches the department column and type we specified. And employee.salary is a float or double. This matches the salary column and type we specified. (Of course we wrap it in NSNumber to stuff it in the dictionary.)

The other parameters to the block correspond to the row in the database. In this example we just needed the object. But it's also possible to index information in the metadata as well.

Next we create the secondary index instance by feeding it all the configuration from above.

```objective-c
YapDatabaseSecondaryIndex *secondaryIndex =
    [[YapDatabaseSecondaryIndex alloc] initWithSetup:setup block:block blockType:blockType];
```

And lastly we need to plug the extension into the database system.

```objective-c
[database registerExtension:secondaryIndex withName:@"idx"];
```

Once plugged in, the extension will be available to use, and will automatically update itself. Remember that you can can register extensions, and unregister extensions at any time. So extensions that you use on a regular basis should be registered on every app launch, as part of the database setup code. Otherwise you can bring up extensions on-the-fly as you're running the app.

For more information about registering & unregistering extensions, see the [[Extensions]] article.

## Using secondary indexes

