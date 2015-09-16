Building AvanceDB on Raspbian 2015-05-05 is fairly involved. If you are confident that you can recover from any screw-ups you make following these instructions then read on, otherwise this may not be for you.

First of all let's make sure we have the latest and greatest baseline:
```bash
sudo apt-get update
sudo apt-get upgrade
```

Now we need to fool `apt` into thinking we are Debian Jessie
```bash
sudo nano /etc/apt/sources.list
```
Replace the text `wheezy` with the text `jessie`. Once you've completed these steps you'll need to restore the original setting.

Now we need to pull the latest package lists for `jessie` onto your pi:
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
After you execute that script snippet your default GCC installation will appear to be 4.9. If you don't want that simply remove the soft-links after this build.