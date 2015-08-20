# Branch management

This repository contains two applications which are distinguished by branches,
[master](/msakuta/SketchCanvas/) and [dokuwiki](/msakuta/SketchCanvas/tree/dokuwiki).
The common source is maintained in [lib](/msakuta/SketchCanvas/tree/lib) branch and
merged to the application branches.

* [master](/msakuta/SketchCanvas/)

The main development branch.  It works without server setup to some extent with the browser's localStorage,
but works better (with uploading functionality) with PHP on the server side.

If the server have Git installed, it can be configured to manage history of figures by Git.
This functionality is enabled by editing conf/config.php which will be automatically generated
when canvas.php is displayed for the first time.

* [lib](/msakuta/SketchCanvas/tree/lib)

The minimal SketchCanvas library that is independent of application.
This branch is created to share SketchCanvas.js between master and dokuwiki branches
while preventing mixing each other's sources.

* [dokuwiki](/msakuta/SketchCanvas/tree/dokuwiki)

A branch for developing a [DokuWiki](https://www.dokuwiki.org/) plugin.

The main page for the plugin is here:
https://www.dokuwiki.org/plugin:sketchcanvas

The plugin is capable of embedding sketches into Wiki pages.
It also incorporates in-place editor that can create or edit figures with the browser.
You can clone this repository into lib/plugin/skcanvas directory of DokuWiki and
checkout dokuwiki branch to use this feature.

* [mediawiki](/msakuta/SketchCanvas/tree/mediawiki)

A branch for developing a [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki) plugin.

This branch is highly experimental and the progress is way behind DokuWiki plugin.
Specifically, you can view the sketches but cannot edit them yet.

* [gitb](/msakuta/SketchCanvas/tree/gitb) (deleted)

It used to be the Git backend branch, but it's now merged to master thus deleted.