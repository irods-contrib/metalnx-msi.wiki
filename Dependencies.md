This post guides you through dependencies for the Metalnx microservices.

### `gcc`
Important note: a C++ compiler must be present in the machine you are working on. If you do not have it, you can install it with the following command:

```bash
$ yum install -y gcc-c++    # CentOS
$ apt-get install -y g++    # Ubuntu
```

### `libxml2` and `libexif`

The `libxml2` package is required for make it possible for the microservices to read *xml* files such as some manifest files for genetic researches. These files usually contain important metadata that can be assigned to project files on an iRODS grid.

Image files also contain metadata that can be extracted and assigned to the original file residing inside an iRODS grid. Image metadata are standardized by the [EXIF][exif-info] model. The `libexif` library provides a way of extracting this information from files.

Both libraries are available on official repositories for CentOS7 and Ubuntu 14. On CentOS7 they can be installed with the following command:

```bash
$ sudo yum install -y libexif-devel libxml2-devel
```

On Ubuntu the same can be achieved with:

```bash
$ sudo apt-get -y install libexif-dev libxml2-dev
```

### `htslib` and `samtools`

The `samtools` library allows Metalnx microservices to get information from `SAM`, `BAM` and `CRAM` files. These libraries binaries are not available on CentOS7 nor Ubuntu 14 offical repositories. It implies that they must be manually compiled, configured and installed.

First of all, download the samtools from the official website:

```bash
$ wget https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2
```

Unzip it:

```bash
$ tar -xvf samtools-1.3.1.tar.bz2 
```

Inside the `samtools-1.3.1` folder, there is also the `htslib-1.3.1` source code. It means that you won't need to download the htslib separately. Go inside the `htslib-1.3.1` directory and build the source files:

```bash
$ cd ~/samtools-1.3.1/htslib-1.3.1
$ ./configure
$ make
$ sudo make install
```

The default installation process of the `htslib` copies the shared object `libhts.so.1.3.1` to the `/usr/local/lib` directory which is not the default search location for libraries. We need to configure linker to look for it on its installation path. To do so, use the following commands:

```bash
$ echo "/usr/local/lib" > /etc/ld.so.conf.d/htslib.conf
$ sudo ldconfig
```

To confirm that the operation was successfully executed:

```bash
$ sudo ldconfig -p | grep hts
        libhts.so.1 (libc6,x86-64) => /usr/local/lib/libhts.so.1
        libhts.so (libc6,x86-64) => /usr/local/lib/libhts.so
```

The next step is to install the `samtools` files. The installation is pretty straightforward:

```bash
$ cd ~/samtools-1.3.1
$ ./configure --without-curses
$ make
$ sudo make install
$ sudo cp *.h /usr/local/include/
```
Those are all dependencies required for the Metalnx microservices to work at runtime.

### `rapidjson`

RapidJSON is required for the version **1.3.0+** of the Metalnx Microservices package.

The Metalnx microservices also depend on the Rapid JSON library in order to do manipulate JSON. For more information about Rapid JSON, check out [rapidjson.org](http://rapidjson.org/).


#### Ubuntu

First of all, add the following repository into the `/etc/apt/sources.list` file:
    
    deb http://us.archive.ubuntu.com/ubuntu vivid main universe

Then, 

    $ sudo apt-get update
    $ sudo apt-get install rapidjson-dev

#### CentOS

You can find instructions on how to install the RapidJson RPM package at [centos.pkgs.org](https://centos.pkgs.org/7/epel-x86_64/rapidjson-devel-1.1.0-2.el7.noarch.rpm.html).

## Build dependencies
This section walks you trough all steps you have to make in order to **compile** the Metalnx microservices. ***The following steps are not required if you are only using the microservices out of the `RPM` or `DEB` packages.***

### cmake (3.5.0+)
- `cmake` is only required if you are building microservices for iRODS 4.2.0+
- iRODS 4.2.0+ requires cmake 3.5.0 or newer
- Instructions on how to install cmake can be found at [cmake.org](https://cmake.org/)

### iRODS 4.2.0+ repositories
- Make sure you have you package repository properly set to download iRODS binaries
- The latest packages can be downloaded from the iRODS `APT` and `YUM` repositories 
- Follow the instructions at [packages.irods.org](https://packages.irods.org) to configure your repository properly

### iRODS Binaries
The following iRODS packages from the iRODS `APT`/`YUM` repositories should be installed:

- irods-database-plugin-postgres         
- irods-dev                              
- irods-externals-avro       
- irods-externals-boost
- irods-externals-clang-runtime
- irods-externals-clang
- irods-externals-cppzmq
- irods-externals-jansson
- irods-externals-libarchive
- irods-externals-zeromq
- irods-runtime                          
- irods-server

*On Ubuntu, for instance, you can find the iRODS packages available for download by running* `apt-cache search irods`. *On CentOS, you can do the same by running* `yum search irods`.