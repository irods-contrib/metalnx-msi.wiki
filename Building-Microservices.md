This post provides you a guideline on how to build the Metalnx MSI shared objects with `cmake` for iRODS 4.2.0+.

# Dependencies

### cmake (3.5.0+)
- Instructions on how to install cmake can be found at [cmake.org](https://cmake.org/).
- iRODS 4.2.0+ requires cmake 3.5.0 or newer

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

__Note:__ A C++ compiler must be present in the machine you are working on. If you do not have it, you can install it with the following command:
```bash
$ yum install -y gcc-c++    # CentOS
$ apt-get install -y g++    # Ubuntu
```

First of all, download the samtools from the official website:

```bash
$ wget https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2
```

Unzip it:

```bash
$ tar -xvf samtools-1.3.1.tar.bz2 
```

Inside the `samtools-1.3.1` folder, there is also the `htslib-1.3.1` source code. It means that you won't need to download the htslib separately.

Go inside the `htslib-1.3.1` directory and build the source files:

```bash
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

# Clone the Metalnx MSI repository

Before going any further, make sure your dev environment meets all requirements listed on the *Dependencies* section.

Assuming that you have a clean environment, clone the MSI repository:

    git clone https://github.com/Metalnx/metalnx-msi.git

*Note that versions of the MSI project prior to 1.2.0 still use the old iRODS compilation pipeline. If you want to build the microservices for iRODS 4.2.0+, make sure you upgrade your repository to the version 1.2.0+.*

So, if you `cd` into `metalnx-msi`, you should see:

    drwxr-xr-x  2 test test  4096 May  3 02:08 build
    -rw-r--r--  1 test test  4748 May  3 02:08 CMakeLists.txt
    drwxr-xr-x  3 test test  4096 May  3 02:08 docs
    drwxr-xr-x  8 test test  4096 May  3 02:08 .git
    -rw-r--r--  1 test test   326 May  3 02:08 .gitignore
    -rw-r--r--  1 test test   617 May  3 02:08 LICENSE
    drwxr-xr-x 11 test test  4096 May  3 02:08 microservices
    -rw-r--r--  1 test test 92550 May  3 02:08 OPEN_SOURCE_USE.md
    drwxr-xr-x  2 test test  4096 May  3 02:08 packaging
    -rw-r--r--  1 test test  1301 May  3 02:08 README.md
    drwxr-xr-x  4 test test  4096 May  3 02:08 tests
    -rw-r--r--  1 test test    75 May  3 02:08 VERSION

# Build

Now that you have all dependencies installed and the latest version of the repository, it is very simple to build the shared objects.

The `build` directory will be used to build all microservices and keep the files generated after compiling the code separated from the rest of the repository files.

    $ cd build/
    $ ls -la
    -rw-r--r-- 1 test test   64 May  3 02:22 README.md

As you can see from the commands above, the build folder contains only a single `README` file. Let's run `cmake` and see what happens.

    $ cmake ..

The command above generates native makefiles depending on your platform. The `..` parameter tells `cmake` where to find the `CMakeLists.txt` file that specifies all compilation parameters. 

After running the `cmake` command, you will see lots of compilation logs on the screen. At the end of this process, you should see the message: `Build files have been written to: /home/test/metalnx-msi/build`.

Listing the `build` directory we can see that more files were created:

    $ ls -la
    total 84
    drwxr-xr-x  4 test test  4096 May  3 02:29 .
    drwxr-xr-x  8 test test  4096 May  3 02:22 ..
    -rw-r--r--  1 test test 15308 May  3 02:29 CMakeCache.txt
    drwxr-xr-x 12 test test  4096 May  3 02:29 CMakeFiles
    -rw-r--r--  1 test test  6903 May  3 02:29 cmake_install.cmake
    -rw-r--r--  1 test test  4663 May  3 02:29 CPackConfig.cmake
    -rw-r--r--  1 test test  5102 May  3 02:29 CPackSourceConfig.cmake
    -rw-r--r--  1 test test 24172 May  3 02:29 Makefile
    drwxr-xr-x  3 test test  4096 May  3 02:29 microservices
    -rw-r--r--  1 test test    64 May  3 02:22 README.md

Finally, just run `make` to create the Metalnx microservices:

    $ make

All microservices will be placed inside the build directory too:

    $ ls -la
    ...
    -rwxr-xr-x  1 test test 186193 May  3 02:36 libmsiget_illumina_meta.so
    -rwxr-xr-x  1 test test 172724 May  3 02:36 libmsiobjget_microservices.so
    -rwxr-xr-x  1 test test 138499 May  3 02:36 libmsiobjget_version.so
    -rwxr-xr-x  1 test test 143274 May  3 02:36 libmsiobjjpeg_extract.so
    -rwxr-xr-x  1 test test 143032 May  3 02:36 libmsiobjput_mdbam.so
    -rwxr-xr-x  1 test test 143626 May  3 02:36 libmsiobjput_mdmanifest.so
    -rwxr-xr-x  1 test test 143173 May  3 02:36 libmsiobjput_mdvcf.so
    -rwxr-xr-x  1 test test 138695 May  3 02:36 libmsiobjput_populate.so
    ...

All you have to do now is to copy those shared objects to `/usr/lib/irods/plugins/microservices/`, so iRODS is able to find them.