# Branch management

Currently there are two main development branches:

* [master](/msakuta/SketchCanvas/)

The main development branch.  It works with only browser's localStorage,
but works better (with uploading functionality) with PHP on the server side.

If the server have Git installed, it can be configured to manage history of figures by Git.
This functionality is enabled by editing conf/config.php which will be automatically generated
when canvas.php is displayed for the first time.

* [dokuwiki](/msakuta/SketchCanvas/tree/dokuwiki)

A branch for developing a [DokuWiki](https://www.dokuwiki.org/) plugin.
The plugin is capable of embedding sketches into Wiki pages.

* [gitb](/msakuta/SketchCanvas/tree/gitb) (deleted)

It used to be the Git backend branch, but it's now merged to master thus deleted.