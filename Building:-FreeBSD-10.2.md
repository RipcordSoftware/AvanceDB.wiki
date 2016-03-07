The following steps **might** get you a working AvanceDB on FreeBSD 10.2. However it probably won't since we haven't finished it yet.

```bash
pkg install gmake
pkg install libtool
pkg install gettext
pkg install wget
pkg install curl
pkg install boost-libs
pkg install pkg-config
pkg install rsync
```

There seems to be an issue generating code coverage with clang on FreeBSD. To resolve the problem remove all references to `--coverage` from the files in `**/nbproject`.

To build:
```bash
gmake -j 2 CXX="c++ -I/usr/local/include -L/usr/local/lib" CONF=Release
```