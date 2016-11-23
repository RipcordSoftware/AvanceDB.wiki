Building AvanceDB on Raspbian 2015-05-05 is fairly involved. If you are confident that you can recover from any screw-ups you make following these instructions then read on, otherwise this may not be for you.

First of all let's make sure we have the latest and greatest baseline:
```bash
sudo apt-get update
sudo apt-get upgrade
```

Now we need to fool `aptitude` into thinking your Pi is running Debian Jessie:
```bash
sudo nano /etc/apt/sources.list
```
Replace the text `wheezy` with the text `jessie`. Once you've completed **all** these steps you'll need to restore the original setting.

Now we need to pull the latest package lists for `jessie` onto your Pi:
```bash
sudo apt-get update
```

Next we have to install GCC 4.9 since the default wheezy GCC is *way* too old.
```bash
sudo apt-get install gcc-4.9 g++-4.9
sudo ln -s /usr/bin/g++-4.9 /usr/local/bin/g++
sudo ln -s /usr/bin/gcc-4.9 /usr/local/bin/gcc
sudo ln -s /usr/bin/gcov-4.9 /usr/local/bin/gcov
```
After you execute that script snippet your default GCC installation will appear to be 4.9. If you don't want that simply remove the soft-links **after** you've completed the build below.

Almost there, we just need some additional dependencies:
```bash
sudo apt-get install libboost-all-dev
sudo apt-get install m4
```

Now we can pull the code, make a directory under your home directory, change to it and run the following:
```bash
git clone --recursive https://github.com/RipcordSoftware/AvanceDB.git
cd AvanceDB
make CC=gcc-4.9 CXX=g++-4.9 CONF=Release -j2
```
Assuming all went well you should have a built AvanceDB release binary under `src/avancedb/dist/Release/GNU-Linux-x86`, change to that directory and run it:
```bash
cd src/avancedb/dist/Release/GNU-Linux-x86
./avancedb
```
You can validate that AvanceDB is running by pointing your browser to port 5994 on the Pi, you should see something like:
```json
{"couchdb":"Welcome","avancedb":"Welcome","uuid":"a2db86472466bcd02e84ac05a6c86185","version":"1.6.1","vendor":{"version":"0.0.1","name":"Ripcord Software"}}
```

You should restore the original `wheezy` aptitude setting now and remove the GCC 4.9 soft-links if you want the default GCC to run other builds.