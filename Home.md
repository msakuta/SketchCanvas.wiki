# Branch management

Currently there are two main development branches:

* [master](/msakuta/ComicPunch/)

The main development branch.  It works with only browser's localStorage,
but works better (with uploading functionality) with PHP on the server side.

If the server have Git installed, it can be configured to manage history of figures by Git.
This functionality is enabled by editing conf/config.php which will be automatically generated
when canvas.php is displayed for the first time.

* [gitb](/msakuta/ComicPunch/tree/gitb) (deleted)

It used to be the Git backend branch, but it's now merged to master thus deleted.