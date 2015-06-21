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
YapDatabaseSecondaryIndexWithObjectBlock block = ^(NSMutableDictionary *dict, NSString *collection, NSString *key, id object){

    if ([object isKindOfClass:[Employee class]])
    {
        Employee *employee = (Employee *)object;
        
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