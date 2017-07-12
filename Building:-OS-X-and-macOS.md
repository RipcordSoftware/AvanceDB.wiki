# Installing

On OS X and macOS you can install AvanceDB with [brew](https://brew.sh/). If you don't already have `brew` installed then run the following command in a terminal window:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Once you have `brew` installed you can install AvanceDB as follows:

```bash
brew install autoconf@2.13 && \
brew install autoconf && \
brew install ripcordsoftware/packages/avancedb
```

You can now install and start AvanceDB as a daemon:

```bash
sudo brew services start ripcordsoftware/packages/avancedb
```

# Building from source

If you want to build AvanceDB on OS X then you'll have to sully your pretty little machine with dev tools. Oh well, here goes:

Firstly we need a C++ compiler, open a command window and type:
```bash
gcc
```
If you are a developer you will probably see the GCC version number information printed in your console window. If you aren't a developer you probably don't have GCC installed and you have been prompted to install it. 

![](http://railsapps.github.io/images/installing-mavericks-popup.png)

You can now choose between Xcode and the basic command line tools (the Install button option). AvanceDB will build with either Xcode or the basic GCC.

Once you have a working GCC you can now install [brew](http://brew.sh/):
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Now we need to ask `brew` to install some dev bits for us:
```bash
brew install boost
brew install pkg-config
brew install wget
brew install cppunit
brew install automake
```

It seems that brew's `boost` installs the `_mt` versions of the atomic and threading libraries, so we have to fix that:
```bash
sudo ln -s /usr/local/lib/libboost_thread-mt.a /usr/local/lib/libboost_thread.a
sudo ln -s /usr/local/lib/libboost_thread-mt.dylib /usr/local/lib/libboost_thread.dylib
sudo ln -s /usr/local/lib/libboost_atomic-mt.a /usr/local/lib/libboost_atomic.a
sudo ln -s /usr/local/lib/libboost_atomic-mt.dylib /usr/local/lib/libboost_atomic.dylib
```

Now we need to do some Python plumbing:
```bash
sudo easy_install pip
sudo pip install json_tools
```

And now we can pull the code, make a directory under your home directory, change to it and run the following:
```bash
git clone --recursive https://github.com/RipcordSoftware/AvanceDB.git
cd AvanceDB
make -j 4 CONF=Release
```

Assuming all went well you should have a built AvanceDB release binary under `src/avancedb/dist/Release/GNU-Linux-x86`, change to that directory and run it:
```bash
cd src/avancedb/dist/Release/GNU-Linux-x86
./avancedb
```
You can validate that AvanceDB is running by pointing your browser to port 5994 on your system, you should see something like:
```json
{"couchdb":"Welcome","avancedb":"Welcome","uuid":"a2db86472466bcd02e84ac05a6c86185","version":"1.6.1","vendor":{"version":"0.0.1","name":"Ripcord Software"}}
```

## Developing with AvanceDB
If you want to develop against AvanceDB you will need a debug build, first we need to install some more packages

```bash
brew install node
brew install couchdb
```

Configure your system to start CouchDB on start-up:
```bash
mkdir -p ~/Library/LaunchAgents
ln -sfv /usr/local/opt/couchdb/*.plist ~/Library/LaunchAgents
```

And now start CouchDB:
```bash
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.couchdb.plist
```

Build in debug mode:
```bash
make -j 2
```
If you have more than two CPU cores on your system then you can increase the value of the `-j` parameter to decrease build times.

Now you can run the tests:
```bash
make test
```