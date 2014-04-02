YapDatabase supports two different forms of encryption:

- whole-database encryption utilizing SQLCipher
- object encryption via the serializer & deserializer

## SQLCipher

[SQLCipher](http://sqlcipher.net) is a SQLite extension that [transparently](http://sqlcipher.net/design) encrypts the entire database, and is available under a [BSD-style license](http://sqlcipher.net/license). SQLCipher support has been added as a Cocoapod subspec. Simply change your Podfile:

    pod 'YapDatabase/SQLCipher'

If you aren't using the SQLCipher subspec, your project won't compile the encryption configuration options to prevent the case of accidentally trying to use encryption when support is not available.

Once the project is configured to use SQLCipher, you then need to tell YapDatabase the passphrase. You do this by setting the `passphraseBlock` of [YapDatabaseOptions](https://github.com/yaptv/YapDatabase/blob/master/YapDatabase/YapDatabaseOptions.h).

```obj-c
YapDatabaseOptions *options = [[YapDatabaseOptions alloc] init];
options.corruptAction = YapDatabaseCorruptAction_Fail;
options.passphraseBlock = ^{
    // You can also do things like fetch from the keychain in here
    return @"super secure passphrase";
};
    
self.database = [[YapDatabase alloc] initWithPath:databasePath
                                 objectSerializer:NULL
                               objectDeserializer:NULL
                               metadataSerializer:NULL
                             metadataDeserializer:NULL
                                  objectSanitizer:NULL
                                metadataSanitizer:NULL
                                          options:options];
```

`passphraseBlock` is intended to help prevent storing the credentials in memory any longer than necessary. This block will be executed on database setup, and when new connections are made to the database.

## Serializer / Deserializer

You can also choose to encrypt specific values using the serializer/deserializer mechanism. This method doesn't encrypt the entire database, and will leave your collections and keys in cleartext. 