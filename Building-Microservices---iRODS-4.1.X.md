This post guides you through the Metalnx MSI compilation pipeline for iRODS 4.1.X. It explains how to build Metalnx MSI from scratch.

If you use iRODS 4.2.0 or newer, go to the [Building Microservices](https://github.com/Metalnx/metalnx-msi/wiki/Building-Microservices) section in this Wiki.

*Note that newer versions of the Metalnx MSI project will only use `cmake` to compile the libraries and create the `RPM` and `DEB` packages*.

### Dependencies

In order to allow iRODS and Metalnx to understand BAM, SAM, CRAM, VCF and Illumina project manifest file formats, you must install additional libraries: `HTSlib` and `samtools`.

#### Installing the irods-dev package, HTSlib and Samtools

Please refer to our [INSTALL](INSTALL.md#resolving-metalnx-msi-dependencies) document before proceeding to the next section.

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
	
> __Note__: This `build` script creates packages according to your OS (*.rpm or *.deb). In order to create `RPMs`,
 it needs the `rpmbuild` package installed. You can install it by running: `yum install -y rpmbuild`

In order to build the MSI package against different versions of iRODS within the same environment, compilation scripts and `make` files have changed a little. 

The MSI package compilation pipeline now relies on two environment variables that tell which iRODS version you are building the package against and where the iRODS libraries are. Those two variables are `IRODSROOT` and `IRODSVERSION`.

Between these two variables, only `IRODSVERSION` is required. If `IRODSROOT` is not set, the compilation scripts will look for the iRODS libraries under `/usr/include/irods/` as before.
	
Now, execute the `build.sh` script

**NOTE:** This command must be executed from the source tree root, otherwise it will NOT work.":

	$ IRODSVERSION=4.1.X IRODSROOT=/tmp/irods-packages/4.1.X ./packaging/build.sh      # building MSI against iRODS libs in a different location
    $ IRODSVERSION=4.1.X ./packaging/build.sh                                           # building MSI against iRODS libs in a standard location

Once completed, your resulting package can be found at `<metalnx_msi_root>/linux-X.XX-<arch>/RPMS/<arch>metalnx-msi-plugins-4.1.X-1.0-DEV.<arch>.<rpm/deb>`.

[irods-dev-download]: http://irods.org/download/
[htslib-download]: https://github.com/samtools/htslib/releases/download/1.3.1/htslib-1.3.1.tar.bz2
[samtools-download]: https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2
