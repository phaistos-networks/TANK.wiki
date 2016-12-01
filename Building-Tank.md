## Building Instructions

Tank depends on [our](http://phaistosnetworks.gr/) Switch library. Due to its breadth, scope and size, it is challenging to OSS it, though [we plan to do it eventually](https://github.com/phaistos-networks/TANK/issues/5). A very lean and stripped down Switch is shipped in the repo, so that you can compile Tank, however please note that:

- Many of the bundled data-structures, containers and functions are either a wrapper over STL, or are written specifically for Tank and differ significantly from the original Switch defs/impls.
- Due to the that, it's possible there are bugs in the Switch included in this repo. If you find any, please report them
- Google's snappy library is also included in Switch/ext_snappy/
- Most of the original Switch containers/functions are more efficient than their STL counterparts, so eventually they will be brought over negating the need for the wrappers

### Compiling Tank
Tank currently compiles on Linux. Support for macOS(nee OSX) and may be other OS/architectures will be implemented soon(if anyone asks for them).

```bash
$> make all
```
This will build both tank(the service), the tank client library(libtank.a), and a [CLI application for accessing Tank brokers](Tank-CLI). Compilation requires clang or gcc. 

You  can move the tank binary anywhere you want and [run](Operation-Modes) it, and then [build an app to use it](Client-API).

You can alternatively [use docker to run Tank](Docker).
