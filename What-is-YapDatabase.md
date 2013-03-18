YapDatabase is a key/value store built atop sqlite for iOS & Mac.
It has the following features:

* **Concurrency**. You can read from the database while another thread is simultaneously making modifications to the database. So you never have to worry about blocking the main thread, and you can easily write to the database on a background thread. And, of course, you can read from the database on multiple threads simultaneously.

* **Built-In Caching**. A configurable object cache is built-in. Of course sqlite has caching too. But it's caching raw bytes, and we're dealing with objects. So having a built-in cache means you can skip the deserialization process, and get your objects even faster.

* **Metadata**. Ever wanted to store extra data along with your object? Like maybe a timestamp of when it was downloaded. Or a fully separate but related object? You're in luck. Metadata support comes standard. Along with its own separate configurable cache too!

* **Collections**. Sometimes a single key isn't enough. Sometimes a collection & key is better. No worries. We've got a database for that.

* **Performance**. Fetch thousands of objects on the main thread without dropping a frame.

* **Objective-C**. A simple to use Objective-C API means you'll be up and running in no time.

***
### CONCURRENCY

It all starts with sqlite. The powerful embedded database builtin to iOS and Mac OS X, and the database used by Apple within Core Data. Sqlite has been around since 2000, which means there's plenty of outdated information on the web about it. Like this often touted bit of mis-information:

**WRONG**: _Writing to a sqlite database locks the file and blocks others threads from concurrently reading it._

**TRUTH**: Starting with v3.7 sqlite added "write ahead logging". Here's what the sqlite [website](http://www.sqlite.org/wal.html) says about WAL:

> 1. WAL is significantly faster in most scenarios.
> 2. WAL provides more concurrency as readers do not block writers and a writer does not block readers.
>    Reading and writing can proceed concurrently.

We built our database from the ground up to explicitly take advantage WAL and the latest improvements in sqlite. You get concurrency out of the box. So reading from the database won't block. Ever. You can still only have a single write transaction at a time, but we handle all those details. So if you've used sqlite directly before, you can say goodbye to worrying about "busy" errors.

***
### CACHING

In addition to concurrency, we added built-in caching. And we didn't settle for NSCache. That wasn't nearly fast enough for us. We built our own caching architecture. And it's often an order of magnitude faster than NSCache.

It's configurable too. Configure the limits per database and per thread at any time.

Plus it's integrated into the concurrency model. So update an object on your background thread and the cache(s) on other threads are automatically updated at the proper time.

***
### METADATA & COLLECTIONS

Do you hate restrictions? Us too.

That's why we didn't settle for plain-old key/value. First we added metadata.

You can store an associated "metadata" object alongside your regular object. The metadata can be anything you need. From a simple timestamp (e.g. when the object was downloaded, or when it expires), to something more complicated like pre-calculated computational results, or perhaps a small subset of regularly used ivars from a much bigger object graph.

Naturally metadata has its own separate dedicated cache. Configure it however you need.

Next we added support for collections. So instead of using key/value, you can use collection/key/value. This comes in handy when you have a bunch of related but separate objects. It's almost like having tons of small databases, but without all the extra overhead.

***
### PERFORMANCE + OBJECTIVE-C

YapDatabase strives to strike the right balance between providing an easy to use objective-c API, and being as close to sqlite as possible. In sqlite there are 3 layers:
- the database file itself
- a "connection" to the database
- a transaction, executed on a connection, to read and/or write

YapDatabase mirrors these layers in objective-c and then heavily optimizes on top of it. The end result is a sense of familiarity for those with sqlite experience, yet no sqlite knowledge is required. The only thing visible is a clean Objective-C API, and only sqlite guru's will notice how the API secretly enforces performance enhancing techniques.