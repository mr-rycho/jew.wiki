Jew (**J**ava log vi**EW**) is a log file viewer. Besides standard functions like tail and highlighting it offers a few cool features like collapsing of stacktraces, quick by-thread filter, superfast scrolling etc.

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew1.png)


***
# Features:

## Stacktrace collapsing

Before:

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew2-1-before.png)

After (key: shift + s to toggle):

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew2-2-after.png)

## Highlighting

The highlighting configuration dialog (key: shift + h):

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew3.png)

## Filtering

### Filtering by thread name (key: t)

Jew can filter the log file by thread name and it does not require you to type the name in. Instead it parses every line (x) and extracts the thread name for you so it only requires to press "t" to see only the lines that belong to the same thread as the line you point the selection with. Also, lines that belong to a stacktrace or other that do not contain the thread name are automatically marked as belonging to a thread of a "previous" line.

(x) press `ctrl`+`shift`+`p` to open parse dialog ~currently there are only 3 parsers embedded: Wildfly, Glassfish and some other. Implementing an editor to allow custom format is planned for the nearest future.~

### Filtering by position in file (keys: [, ], {, } )

You can filter out lines that are before some given line, after some other line or both. Press "[" or "]" tu turn on "before" or "after" filter respectively. Press "{" or "}" to turn it off.

### Filtering by regular expression (key: shift + r)

Type in a regular expression, check the checkboxes and press enter.

## Bookmarks

Press `ctrl`+`shift`+_num_ to set a bookmark. Press `ctrl`+_num_ to go to a bookmark.

## Parsing

You can type in a regexp to filter out thread name to be used in quick by-thread filter. Press `ctrl`+`shift`+`p`.

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew5b.png)

# Keyboard shortcuts

Jew is mainly by keyboard. Press F1 to see a help dialog.

* ` (backtick) - toggle tail on/off . Note that scrolling up, clicking on a line, moving the selection with cursor or searching backwards with turn the tail off automatically
* shift + h - open highlighting dialog. Here you can configure regular expression and back/foreground colors. Note, that the configuration is always written to a single file in your home directory so beware of it when multiple jew instances are open.
* shift + s - toggle stack collapse; there are three modes: not collapsing, collapse the whole stacktrace, collapse but leave 4 lines of every cause
* ctrl + f - open search dialog
* f3 - search again (in direction chosen in the search dialog)
* ctrl + ,/. - search again up/down
* [, ], {, } - turn on/off before/after filter
* t - toggle thread filter. jew can parse lines and extract thread names (has a few built in patterns). this filter allows to quickly switch to a view where only lines belonging to a given thread are presented
* shift + r - configure filter by regular expression. This expression can be inverted so only not matching lines are filtered
* ctrl + t - mark thread for thread list filter. see below
* ctrl + shift + t - activate thread list filter. allows to filter lines that belong only to a few given threads. This is similar to the 't' option but for more than one thread. also it is faster to use ctrl+t/ctrl+shift+t shortcuts to pick threads than to type their names manually in regexp filter window (shift+r)
* shift + t - activate indenting by thread name. makes log lines appear with an indent whose size is randomly assigned to threads. this is intended to make a bit easier to analyze thread interleaving.
* ctrl + shift + p - open parsing dialog. allows to define a regular expression that will extract thread names from lines that can be used by quick by-thread filter (`t`).
* shift + c - toggle class name collapse. removes or partially removes class names. intended for better readability
* ctrl + s - save filtered lines to file
* ctrl + c - copy filtered lines to clipboard
* ctrl + shift + c - copy current line to clipboard
* ctrl + shift + ,/. - navigate through exception causes
* shift + i - toggle window title
* ctrl + sh + [0-9] - toggle bookmark
* ctrl + [0-9] - goto bookmark

## Mouse

* ctrl + mouse wheel - speed x 10
* ctrl + shift + mouse wheel - speed x 100

# Top panel

![](https://github.com/mr-rycho/jew-wiki/blob/master/jew4.png)

Below the title bar:
* top left - the four numbers represent: position in filtered lines, number of filtered lines, position in source file, number of lines in source file
* top right - whether tail is on or off
* bottom left - list of enabled filters
* bottom right - list of threads chosen for thread list filter


# Inside

Jew reads and indexes lines instead of keeping the whole file in memory. Therefore it "should" be capable of viewing "large" files sacrificing a bit of speed.