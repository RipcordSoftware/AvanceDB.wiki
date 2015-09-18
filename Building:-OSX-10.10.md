If you want to build AvanceDB on OSX then you'll have to sully your pretty little machine with dev tools. Oh well, here goes:

Firstly install [brew](http://brew.sh/):
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Now we need to ask `brew` to install some dev bits for us:
```bash
brew install boost
brew install pkg-config
brew install wget
brew install cppunit
```

It seems that brew's `boost` installs the `_mt` versions of the threading libraries, so we have to fix that:
```bash
sudo ln -s /usr/local/lib/libboost_thread-mt.a /usr/local/lib/libboost_thread.a
sudo ln -s /usr/local/lib/libboost_thread-mt.dylib /usr/local/lib/libboost_thread.dylib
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

AvanceDB will build with the default GCC that ships with OSX 10.10, you don't need Xcode.

Assuming all went well you should have a built AvanceDB release binary under `src/avancedb/dist/Release/GNU-Linux-x86`, change to that directory and run it:
```bash
cd src/avancedb/dist/Release/GNU-Linux-x86
./avancedb
```
You can validate that AvanceDB is running by pointing your browser to port 5994 on your system, you should see something like:
```json
{"couchdb":"Welcome","avancedb":"Welcome","uuid":"a2db86472466bcd02e84ac05a6c86185","version":"1.6.1","vendor":{"version":"0.0.1","name":"Ripcord Software"}}
```