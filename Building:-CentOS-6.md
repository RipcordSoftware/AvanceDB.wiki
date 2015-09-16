Building AvanceDB on CentOS 6 isn't easy, this is an old operating system. You'll need to execute the following `yum` steps as root so be careful to follow closely.

Install basic tools:
```bash
yum install curl wget unzip pkgconfig
```

Install development tools and libraries:
```bash
yum install make autoconf git zlib-devel

# add SciLinux for GCC 4.9
pushd /etc/yum.repos.d
wget http://linuxsoft.cern.ch/cern/scl/slc6-scl.repo
yum -y --nogpgcheck install devtoolset-3-gcc devtoolset-3-gcc-c++
popd

# add EPEL for Boost
wget https://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
yum localinstall epel-release-6-8.noarch
yum install boost148 boost148-devel boost148-static
ln -s /usr/lib64/boost148/libboost_thread-mt.a /usr/lib64/boost148/libboost_thread.a
```

Update the shell environment so we use GCC 4.9:
```bash
source /opt/rh/devtoolset-3/enable
```
You may want to put this in your `.profile` or `.bashrc` file to set your environment up correctly each time you start a session.

Now we can pull the code, make a directory under your home directory, change to it and run the following:
```bash
git clone --recursive https://github.com/RipcordSoftware/AvanceDB.git
cd AvanceDB
export CPPFLAGS='-I/usr/include/boost148/ -L/usr/lib64/boost148/'
export LDFLAGS='-L/usr/lib64/boost148/'
make -j 2 CONF=Release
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

# Developing with AvanceDB
If you want to develop against AvanceDB you will need a debug build, first we need to install some more packages as `root`:

```bash
yum install java-1.8.0-openjdk doxygen
yum install ruby ruby-devel lcov
yum install python-devel python-pip
yum install nodejs npm
```

We need to get CouchDB from [EPEL](https://fedoraproject.org/wiki/EPEL):
```bash
wget https://dl.fedoraproject.org/pub/epel/7/ppc64/e/epel-release-7-5.noarch.rpm
yum localinstall epel-release-7-5.noarch.rpm
yum install couchdb
```

Start CouchDB:
```bash
systemctl enable couchdb
systemctl start couchdb
```

You can now build AvanceDB in debug mode:
```bash
make -j 2
```
If you have more than two CPU cores on your system then you can increase the value of the `-j` parameter to decrease build times.

Unfortunately on Fedora `selinux` will prevent the CouchDB `beam` process from opening a port to AvanceDB to replicate. So before running tests you will have to switch the `selinux` mode to `disabled` or `permissive`. For more information see this [page](http://www.crypt.gen.nz/selinux/disable_selinux.html).

Now you can run the tests:
```bash
make test
```