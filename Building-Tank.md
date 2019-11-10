Tank currently compiles on Linux. Support for macOS(nee OSX) and may be other OS/architectures will be implemented soon(if anyone asks for them).

```bash
$> make all
```
This will build both tank(the service), the tank client library(libtank.a), and a [CLI application for accessing Tank brokers](Tank-CLI). Compilation requires clang or gcc. 

You  can move the tank binary anywhere you want and [run](Operation-Modes) it, and then [build an app to use it](Client-API).

You can alternatively [use docker to run Tank](Docker).
