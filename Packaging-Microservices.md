This post provides you a guideline on how to package the Metalnx microservices into `RPM` and `DEB` packages.

# Compilation
Before start packaging anything, make sure you have the Metalnx shared objects available. For more information about compiling microservices, check out the [Building Microservices](https://github.com/Metalnx/metalnx-msi/wiki/Building-Microservices) post in this Wiki.

# iRODS 4.2.0+

## `make` package
Next, it is necessary to create additional files that will be used to create both the `RPM` and `DEB` packages. To do that, run:

    $ make package 

Notice that, `make package` creates two more files in the `build` directory, they are:

    -rw-r--r--  1 test test 322992 May  3 02:51 metalnx-msi-plugins-1.2.0-.tar.gz
    -rw-r--r--  1 test test 452032 May  3 02:51 metalnx-msi-plugins-1.2.0-.tar.Z

Those two files contain the proper directory structure for unpacking.

## `cpack`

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

## iRODS 4.1.X

Once the previous requirements are satisfied, you can build the MSI package. The format of the package will depend on which platform you are executing these commands on. 

That happens because the Metalnx MSI packing system is based on EPM (Enterprise Package Manager), which is part of the iRODS compilation pipeline. The EPM automatically manages the package creation depending on which platform it is running on.

The first step is make sure you have the `metalnx-msi` sources downloaded and a terminal session opened on the source tree root:

    $ cd metalnx-msi
	
Then you have to make sure your Linux user has execution permission on the `build.sh` script:

    $ chmod u+x packaging/build.sh
	
__Note__: This `build` script creates packages according to your OS (*.rpm or *.deb). In order to create `RPMs`, it needs the `rpmbuild` package installed. You can install it by running: 

    yum install -y rpmbuild

In order to build the MSI package against different versions of iRODS within the same environment, compilation scripts and `make` files have changed a little. 

The MSI package compilation pipeline now relies on two environment variables that tell which iRODS version you are building the package against and where the iRODS libraries are. Those two variables are `IRODSROOT` and `IRODSVERSION`.

Between these two variables, only `IRODSVERSION` is required. If `IRODSROOT` is not set, the compilation scripts will look for the iRODS libraries under `/usr/include/irods/` as before.
	
Now, execute the `build.sh` script. **This command must be executed from the source tree root, otherwise it will NOT work**:

    $ IRODSVERSION=4.1.X ./packaging/build.sh     

The command above builds the microservices against iRODS libs in a standard location. It is possible to set a different location for the irods libraries. To do that, you just need to speficify the library path on the `IRODSROOT` and the `IRODSVERSION` variable sets the iRODS version.    

    $ IRODSVERSION=4.1.X IRODSROOT=/tmp/irods-packages/4.1.X ./packaging/build.sh                                

Once completed, your resulting package can be found at `<metalnx_msi_root>/linux-X.XX-<arch>/RPMS/<arch>metalnx-msi-plugins-4.1.X-1.X.X-DEV.<arch>.<rpm/deb>`.
