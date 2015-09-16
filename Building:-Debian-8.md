Building AvanceDB on Debian 8 is pretty easy. You'll need to execute the following steps as root or by prefixing the command lines with `sudo`.

Install basic tools:
```bash
apt-get install curl wget vim nano unzip pkgconf openssh-server
```

Install development tools and libraries:
```bash
apt-get install g++ make autoconf git libboost-all-dev
apt-get install openjdk-7-jre doxygen
apt-get install ruby lcov
apt-get install python-dev python-pip
apt-get install nodejs npm
```

Soft-link the `nodejs` binary as `node`:
```bash
ln -s /usr/bin/nodejs /usr/bin/node
```