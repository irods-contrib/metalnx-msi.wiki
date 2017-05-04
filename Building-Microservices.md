This post guides you through the Metalnx MSI compilation pipeline for iRODS 4.2.0+ and 4.1.X. It explains how to build Metalnx MSI from scratch for both versions of iRODS.

**If you have already installed Metalnx microservices following the [Getting Started](https://github.com/Metalnx/metalnx-msi/wiki/Getting-Started) notes, this step is not required.**

Before you dig deeper into building all microservices from scratch, make sure you have all dependencies installed in your system. For more information about the dependecies required by Metalnx, check out the [Dependencies](https://github.com/Metalnx/metalnx-msi/wiki/Dependencies) post.

# Clone the Metalnx MSI repository

Make sure your dev environment meets all requirements listed on the [Dependencies](https://github.com/Metalnx/metalnx-msi/wiki/Dependencies) post.

Assuming that you have a clean environment, clone the MSI repository:

    git clone https://github.com/Metalnx/metalnx-msi.git

*Note that versions of the MSI project prior to 1.2.0 still use the old iRODS compilation pipeline. If you want to build the microservices for iRODS 4.2.0+, make sure you upgrade your repository to the version 1.2.0+.*

So, if you `cd` into `metalnx-msi`, you should see:
    
    $ cd ~/metalnx-msi
    $ ls -la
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

# iRODS 4.2.0+
This section explains how to build the Metalnx microservices with `cmake` for iRODS 4.2.0+.

## Build with `cmake`

Now that you have all dependencies installed and the latest version of the repository, it is very simple to build the shared objects. The `build` directory is where all microservices can be found after compiling the code.

    $ cd build/
    $ ls -la
    -rw-r--r-- 1 test test   64 May  3 02:22 README.md

As you can see from the commands above, the build folder initially contains only a single `README` file. Let's run `cmake` and see what happens.

    $ cmake ..

The command above generates native makefiles depending on your platform. The `..` parameter tells `cmake` where to find the `CMakeLists.txt` file that specifies all compilation parameters. 

After running the `cmake` command, lots of logs will show up on the screen. At the end of this process, the following message should be displayed: `Build files have been written to: /home/test/metalnx-msi/build`.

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

Done! We just built the Metalnx microservices from the source code. All you have to do now is to copy those shared objects to `/usr/lib/irods/plugins/microservices/`, so iRODS is able to find them.

# iRODS 4.1.X
This section explains how to build the Metalnx MSI shared objects for iRODS 4.1.X. Make sure your dev environment meets all requirements listed on the [Microservices Dependencies](https://github.com/Metalnx/metalnx-msi/wiki/Microservices-Dependencies) post.

*Note that newer versions (1.2.0+) of the Metalnx MSI project will only use `cmake` to compile the libraries and create the `RPM` and `DEB` packages. If you use iRODS 4.2.0 or newer, go back to the iRODS 4.2.0 section.*.

## Build
To create the shared objects for iRODS 4.1.X make sure you have the 1.1.0 version of the Metalnx MSI project. Newer versions of the code have a new compilation pipeline using `cmake`.

So, in order to build all `*.so`, just run:

    $ cd ~/metalnx-msi
    $ make

`make` will create all shared objects in the `metalnx-msi` directory. All you have to do is to copy them into `/var/lib/irods/plugins/microservices`, so iRODS is able to find them.