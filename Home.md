# Branch management

Currently there are two main development branches:

* master
The main development branch.  It works with only browser's localStorage,
but works better (with uploading functionality) with PHP on the server side.

* gitb
The Git backend branch.  It requires the server to have Git installed.
Probably we would merge this branch to master, while making Git backend support
optional by configuration files.