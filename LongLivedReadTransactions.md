### The following article applies to version 2.0+

_Transactions are great. Except when they're not._

From an abstract perspective, it's easy to think in terms of transactions. We execute a read-write transaction and make some changes to the database. And after the transaction is complete we know that future transactions will see the changes. But the problem is, we don't always think in terms of transactions. This is especially true on the main thread. Consider the following code:

```objective-c
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    __block id onSaleItem = nil;
    [databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction){
        onSaleItem = [[transaction ext:@"view"] objectAtIndex:indexPath.row inGroup:@"sales"];
    }];
    
    // configure and return cell...
}
```

At first glance, this code looks correct. In fact, this is the natural and recommended way to write this code. But what about in terms of transactions? What happens if we execute a read-write transaction on a background thread and remove a bunch of sales items? And meanwhile the main thread is chugging away, scrolling the tableView, and invoking the above dataSource method?

The answer is that things are going to get out-of-sync. At least temporarily. View controllers such as tableViews and collectionViews require a stable data source. The underlying data needs to remain in a consistent state, until the main thread is able to process a notification (for example), and update the view controller and underlying data in a synchronized fashion.

This is where **long-lived read-only transactions** come in.

A read-only transaction represents an immutable snapshot-in-time of the database. But the traditional block-based architecture limits the duration of the snapshot. Long-lived transactions allow you to "bookmark" a snapshot of the database, and ensure that all future read-only transactions use the previously "bookmarked" snapshot. Furthermore, the long-lived architecture allows you to move your "bookmarked" snapshot forward in time in a single atomic operation.

The architecture was designed to solve the main thread dilemma highlighted previously.

**Step One** is to begin a long-lived transaction:

```objective-c
- (void)viewDidLoad
{
    [databaseConnection beginLongLivedReadTransaction];

    // ...
}
```

After invoking the ```beginLongLivedReadTransaction``` method, then future invocations of ```readWithBlock``` or ```asyncReadWithBlock``` will use the snapshot that was "bookmarked" at the point-in-time in which you called ```beginLongLivedReadTransaction```.

Now, obviously, you don't want to stay on the same snapshot forever. When the database changes, you want to update your view.

**Step Two** is to listen for YapDatabaseModifiedNotification's:

```objective-c
- (void)viewDidLoad
{
    [databaseConnection beginLongLivedReadTransaction];

    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(yapDatabaseModified:)
                                                 name:YapDatabaseModifiedNotification
                                               object:database];
}

- (void)yapDatabaseModified:(NSNotification *)notification
{
    [database beginLongLivedReadTransaction]; // End & Re-Begin the long-lived transaction atomically
    [self updateTableOrViewOrWhatever];
}
```

