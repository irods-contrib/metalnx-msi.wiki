This post guides you through the Metalnx MSI compilation pipeline for iRODS 4.2.0+ and 4.1.X. It explains how to build Metalnx MSI from scratch for both versions of iRODS.

# Dependencies

Before you dig deeper into building all microservices from scratch, make sure you have all dependencies installed in your system. For more information about the dependecies required by Metalnx, check out the [Microservices Dependencies](https://github.com/Metalnx/metalnx-msi/wiki/Microservices-Dependencies) post.

# iRODS 4.2.0+
This section explains how to build the Metalnx microservices with `cmake` for iRODS 4.2.0+.

## Clone the Metalnx MSI repository

Make sure your dev environment meets all requirements listed on the [Microservices Dependencies](https://github.com/Metalnx/metalnx-msi/wiki/Microservices-Dependencies) post.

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
This section explains how to build the Metalnx MSI shared objects for iRODS 4.1.X. 

*Note that newer versions (1.2.0+) of the Metalnx MSI project will only use `cmake` to compile the libraries and create the `RPM` and `DEB` packages. If you use iRODS 4.2.0 or newer, go back to the iRODS 4.2.0 section.*.

### Dependencies

In order to allow iRODS and Metalnx to understand `BAM`, `SAM`, `CRAM`, `VCF` and `Illumina` project manifest file formats, you must install additional libraries: `HTSlib`, `samtools` and the `irods-dev` package.

On DEB-based or RPM-based systems, you will need the basic development tools in order to download, compile and install samtools (C++ compiler, make):

    $ wget https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2
    $ tar -xvf samtools-1.3.1.tar.bz2											  
    $ cd samtools-1.3.1
    $ ./configure --without-curses
    $ make
    $ sudo make install
    $ sudo cp *.h /usr/local/include/

#### Building package

Once the previous requirements are satisfied, you can build the MSI package. The format of the package will depend on which platform you are executing these commands on. 

That happens because the Metalnx MSI packing system is based on EPM (Enterprise Package Manager), which is part of the iRODS compilation pipeline. The EPM automatically manages the package creation depending on which platform it is running on.

The first step is make sure you have the `metalnx-msi` sources downloaded and a terminal session opened on the source tree root:

    $ cd metalnx-msi
	
Then you have to make sure your Linux user has execution permission on the `build.sh` script:

    $ chmod u+x packaging/build.sh
	
__Note__: This `build` script creates packages according to your OS (*.rpm or *.deb). In order to create `RPMs`, it needs the `rpmbuild` package installed. You can install it by running: `yum install -y rpmbuild`

In order to build the MSI package against different versions of iRODS within the same environment, compilation scripts and `make` files have changed a little. 

The MSI package compilation pipeline now relies on two environment variables that tell which iRODS version you are building the package against and where the iRODS libraries are. Those two variables are `IRODSROOT` and `IRODSVERSION`.

Between these two variables, only `IRODSVERSION` is required. If `IRODSROOT` is not set, the compilation scripts will look for the iRODS libraries under `/usr/include/irods/` as before.
	
Now, execute the `build.sh` script:

**NOTE:** This command must be executed from the source tree root, otherwise it will NOT work.":

    $ IRODSVERSION=4.1.X IRODSROOT=/tmp/irods-packages/4.1.X ./packaging/build.sh      # building MSI against iRODS libs in a different location
    $ IRODSVERSION=4.1.X ./packaging/build.sh                                           # building MSI against iRODS libs in a standard location

Once completed, your resulting package can be found at `<metalnx_msi_root>/linux-X.XX-<arch>/RPMS/<arch>metalnx-msi-plugins-4.1.X-1.0-DEV.<arch>.<rpm/deb>`.

[irods-dev-download]: http://irods.org/download/
[htslib-download]: https://github.com/samtools/htslib/releases/download/1.3.1/htslib-1.3.1.tar.bz2
[samtools-download]: https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2