This post provides you a guideline on how to package the Metalnx microservices into `RPM` and `DEB` packages.

### Compilation
Before start packaging anything, make sure you have the Metalnx shared objects available. For more information about compiling microservices, check out the `Build Microservices` post in this Wiki.

### make package
Next, it is necessary to create additional files that will be used to create both the `RPM` and `DEB` packages. To do that, run:

    $ make package 

Notice that, `make package` creates two more files in the `build` directory, they are:

    -rw-r--r--  1 test test 322992 May  3 02:51 metalnx-msi-plugins-1.2.0-.tar.gz
    -rw-r--r--  1 test test 452032 May  3 02:51 metalnx-msi-plugins-1.2.0-.tar.Z

Those two files contain the proper directory structure for unpacking.

### cpack

For more information, check out [CMake: Packaging With CPack](https://cmake.org/Wiki/CMake:Packaging_With_CPack).

#### RPM
    $ cpack -G RPM

#### DEB
    $ cpack -G DEB