The following steps will probably get you a working AvanceDB on FreeBSD 10.2. If you run into any issues let us know and we'll try to help out.

```bash
pkg install gmake
pkg install autoconf213
pkg install automake
pkg install libtool
pkg install gettext
pkg install wget
pkg install curl
pkg install boost-libs
pkg install pkg-config
pkg install rsync
```

There seems to be an issue generating code coverage with clang on FreeBSD. To resolve the problem remove all references to `--coverage` from the files in `**/nbproject`.

To build in Release mode:
```bash
gmake -j 2 CC=clang CXX=clang++ CXXFLAGS="-I/usr/local/include" LDFLAGS="-L/usr/local/lib" CONF=Release
```