### The following article applies to version 2.0+

_There's an extension for that._

Most of us are used to "regular" databases. That is, we're used to tables, columns, indexes, and SQL queries. Which explains the general reaction when we hear the term "key-value database":

> But I can't use that! I need my SQL queries. Because I need to sort my data for display in a table view.

Relax. YapDatabase has you covered.

### What are "views"?

Imagine you want to display your data in a table. How would you go about it? You would start by answering the following questions:

- Do you want to display all your data, or just a subset of it?
- Do you want to group it into sections?
- How do you want to sort the objects?

In SQL this translates into:
- WHERE ...     (filter)
- GROUP BY ...  (group)
- ORDER BY ...  (sort)

A view provides the same functionality. In fact, the term "view" is meant to describe a particular way of "viewing" your data.

When you create a view you start by answering the 3 questions above. But you don't do so with an esoteric SQL query string. It's even easier. You simply provide a block of code.

_Code ?!? Like I can use regular old objective-c code ?!?_

Yup. For example, the sorting block is kinda like writing a compare method. It's both easy and powerful because you have access to any code you need. (So if you've ever wanted to sort strings using Apple's localized string compare methods, then you're in luck.) More on this in a moment.

A view is also "persistent".

In SQL, you would need to setup your query, and then execute it. If you made modifications to the database, then you'd need to run your query all over again.

With views, you set it up once and you're done. Any modifications to the database are automatically handled by the view, and it updates itself.

If you're familiar with Core Data, then you can also think of a view like a NSFetchedResultsController. And in fact a view also has a notification mechanism that tells you when something changed, and exactly what indexes where added, deleted, moved, etc.

### Initializing a view

