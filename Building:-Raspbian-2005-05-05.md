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