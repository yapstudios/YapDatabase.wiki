_There's an extension for that._

The full text search extension for YapDatabase is built atop the [FTS](http://www.sqlite.org/fts3.html) module for SQLite. The FTS module was contributed by Google. As you might imagine, it's pretty fast. Especially when you compare it to Core Data:

> I wrote a simple sample app in order to see what kind of performance gain I might see from using a separate full text index in SQLite. The app loads 1682 text files from textfiles.com (where else?), that’s about 42mb of plain text, into both Core Data model objects and an SQLite database. I then timed how long it took to find a single word using both a full text query and a core data fetch request. For one query running on the main thread on slowest device I have (a 4th gen. iPod touch) the Core Data fetch took 9.34 seconds while the SQLite query only took 1.48 seconds. ([link](http://www.adevelopingstory.com/blog/2013/04/adding-full-text-search-to-core-data.html))

With the full text search extension, you can have search up and running in minutes.

## Intro to extensions

