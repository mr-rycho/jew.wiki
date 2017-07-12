Jew (**J**ava log vi**EW**) is a log file viewer. Besides standard functions like tail and highlighting it offers a few cool features like collapsing of stacktraces, quick by-thread filter, superfast scrolling etc.

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew1.png)


***
# Features:

## Stacktrace collapsing

Before:

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew2-1-before.png)

After:

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew2-2-after.png)

## Highlighting

The highlighting configuration dialog:

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew3.png)

## Filter by thread name

Jew can filter the log file by thread name and it does not require you to type the name in. Instead it parses every line (x) and extracts the thread name for you so it only requires to press "t" to see only the lines that belong to the same thread as the line you point the selection with. Also, lines that belong to a stacktrace or other that do not contain the thread name are automatically marked as belonging to a thread of a "previous" line.

(x) currently there are only 3 parsers embedded: Wildfly, Glassfish and some other. Implementing an editor to allow custom format is planned for the nearest future.

