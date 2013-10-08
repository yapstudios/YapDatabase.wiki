YapDatabase was designed with concurrency in mind. But that doesn't mean its impossible to shoot yourself in the foot. Arm yourself with knowledge so you never have any "_accidents_".

***
### Connections, queues & deadlock

One of the powerful features of the YapDatabase architecture is that connections are thread-safe. That means that you can share a single YapDatabaseConnection amongst multiple threads. For example:

```objective-c
- (void)asyncSolveProblem:(Problem *)p forKey:(NSString *)key
{
    // Solve complex math problem on a background thread (in the thread pool)
    dispatch_queue_t concurrentQ = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
    dispatch_async(concurrentQ, ^{
        
        Answer *a = [complexMath solveProblem:p];
        
        // Now save the answer to the database.
        // The databaseConnection is thread-safe so this is safe,
        // even though other threads my be using it simultaneously.
        [databaseConnection asyncReadWriteWithBlock:^(YapDatabaseReadWriteTransaction *transaction) {
            
            [transaction setObject:a forKey:key];
        }];
    });
}
```

All connections have an internal serial dispatch queue. And all operations on a connection (such as executing a transaction) go through this internal serial queue. So its rather easy to conceptualize the nature of the thread-safety within a single connection: All transactions executed on connectionA will execute in a serial fashion.

The main thing to watch out for is executing a transaction within a transaction. This is not allowed, and will result in **DEADLOCK** :

```objective-c
- (void)deadlock1
{
    [databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction) {
        
        id deadlock = [self deadlock2];
    }];
}

- (id)deadlock2
{
    __block id uh_oh = nil;
    [databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction) {
        
        uh_oh = [transaction objectForKey:@"deadlock"];
    }];

    return uh_oh;
}
```

This is the most common reason we hear deadlock reports. Now that you understand the problem, I'm sure you can come up with multiple solutions. We'll present one such solution here. Not because its the best solution, but rather because its one that is thought of the least.

```objective-c
- (float)estimatedCostsForAddress:(Address *)addr
{
    float taxes = 0.0;

    [databaseConnection readWithBlock:^(YapDatabaseReadTransaction *transaction) {
        
        taxes += [self propertyTaxesForAddress:addr withTransaction:transaction];
        taxes += [self hoaFeesForAddress:addr withTransaction:transaction];
    }];

    return taxes;
}

- (float)propertyTaxesForAddress:(Address *)addr withTransaction:(YapDatabaseReadTransaction *)transaction
{
    NSString *key = [NSString stringWithFormat:@"%d", addr.zip];

    return [[transaction objectForKey:key] floatValue];
}
```

Yup, it's safe to pass a transaction object to helper methods.

Remember:
- This is just one example of a solution.
- A transaction object should never be saved as an ivar. That won't work.

***
### To share or not to share

