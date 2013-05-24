### The following article applies to version 2.0+

YapDatabase supports extensions. It ships with several useful extensions, and you can write your own as well. The following extensions are currently planned:

* Secondary Indexes
* Views
* Full Text Search
* R-Tree's

Extensions work rather seamlessly as they were designed to match the existing architecture.

### How extensions work (overview)

An extension implements a number of "hook" methods. YapDatabase automatically invokes these hooks in response to changes that are made to the database. Let's look at a concrete example:

```objective-c
[databaseConnection readWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction){

    [transaction setObject:myObject forKey:@"abc123"];
}];
```
The above code doesn't look any different from how you're used to interacting with the database. But internally, your change to the database is forwarded to any extension you may be using. Essentially, there is a hook method that corresponds to ```setObject:forKey:``` that extensions implement. They take part in the read-write transaction and have full access to the sqlite internals.

So an extension may create it's own sqlite table. Or perhaps multiple tables. Or perhaps it uses an existing sqlite module (which may in turn create its own virtual table). Or perhaps the extension resides fully in memory. It all depends on what the extension is trying to achieve.

