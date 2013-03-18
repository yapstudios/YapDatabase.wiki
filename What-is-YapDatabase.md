YapDatabase is a key/value store built atop sqlite. It has the following features:

* **Concurrency**. You can read from the database on multiple threads simultaneously. Furthermore, you can read while another thread is making modifications to the database. So you never have to worry about blocking the main thread, and you can easily write to the database on a background thread.

* **Built-In Caching**. A configurable object cache is built-in. Of course sqlite has caching too. But it's caching raw bytes, and we're dealing with objects. So having a built-in cache means you can skip the deserialization process, and get your objects even faster.

* **Metadata**. Ever wanted to store extra data along with your object? Like maybe a timestamp of when it was downloaded. Or a fully separate but related object? You're in luck. Metadata support comes standard. Along with its own separate configurable cache too!

* **Collections**. Sometimes a single key isn't enough. Sometimes a collection & key is better. No worries. We've got a database for that.

* **Performance**. Is YapDatabase the fastest thing ever invented? No. But you can fetch thousands of objects without dropping a frame. Pair that with a simple Objective-C API and you just might have a winner.