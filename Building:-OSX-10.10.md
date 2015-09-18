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