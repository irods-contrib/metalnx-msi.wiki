This post provides you a guideline on how to build the Metalnx MSI shared objects with `cmake`.

# Prerequisites

### cmake (3.5.0+)
- You can find instructions on how to install cmake at [cmake.org](https://cmake.org/).
- iRODS requires cmake 3.5.0 or newer

### iRODS 4.2.0+ repositories
- Make sure you have you package repository properly set to download iRODS binaries
- The latest packages can be downloaded from the iRODS APT and YUM repositories 
- Follow the instructions at [packages.irods.org](https://packages.irods.org) to configure your repository properly

### iRODS Binaries
Make sure you install the following iRODS packages from the iRODS APT/YUM repositories:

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

# Clone the Metalnx MSI repository

Before going any further, make sure your dev environment meets all requirements listed on the *Prerequisites* section.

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

