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