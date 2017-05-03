This post provides you a guideline on how to package the Metalnx microservices into `RPM` and `DEB` packages.

### Compilation
Before start packaging anything, make sure you have the Metalnx shared objects available. For more information about compiling microservices, check out the [Build Microservices](https://github.com/Metalnx/metalnx-msi/wiki/Building-Microservices) post in this Wiki.

### make package
Next, it is necessary to create additional files that will be used to create both the `RPM` and `DEB` packages. To do that, run:

    $ make package 

Notice that, `make package` creates two more files in the `build` directory, they are:

    -rw-r--r--  1 test test 322992 May  3 02:51 metalnx-msi-plugins-1.2.0-.tar.gz
    -rw-r--r--  1 test test 452032 May  3 02:51 metalnx-msi-plugins-1.2.0-.tar.Z

Those two files contain the proper directory structure for unpacking.

### cpack

CPack is a cross-platform software packaging tool. It uses the generators concept from CMake, to abstract package generation on specific platforms. For more information, check out [CMake: Packaging With CPack](https://cmake.org/Wiki/CMake:Packaging_With_CPack).

Finally, let's create the packages. The last step is to run `cpack -G <package>` where `<package>` is replaced by `RPM` and `DEB`.

#### RPM
The following command will create the `RPM` package with the Metalnx microservices.

    $ cpack -G RPM

After running the above command, `cpack` will display the following message at the end: `CPack: - package: /test/metalnx-msi/build/metalnx-msi-plugins-1.2.*-.rpm generated.`

#### DEB
The following command will create the `DEB` package with the Metalnx microservices.

    $ cpack -G DEB

After running the above command, `cpack` will display the following message at the end: `CPack: - package: /test/metalnx-msi/build/metalnx-msi-plugins-1.2.*-.deb generated.`

As a result, you will have the corresponding package inside the build directory.
