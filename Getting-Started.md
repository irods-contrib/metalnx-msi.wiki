# Before Installation
Make sure your system has all dependencies necessary for the Metalnx MSI package to work. For more information about it, check out the [Dependencies](https://github.com/Metalnx/metalnx-msi/wiki/Dependencies) section on our Wiki.

# Download Binary Packages
**You do not need to build the microservices manually**. We provide both `rpm` and `deb` packages for you to install them very easily:

- [Download RPM Package](https://bintray.com/metalnx/rpm/download_file?file_path=metalnx-msi-plugins-1.2.0-2.rpm)
- [Download DEB Package](https://bintray.com/metalnx/deb/download_file?file_path=pool%2Fe%2Femc-metalnx-msi%2Fmetalnx-msi-plugins-1.2.0-2.deb)

In case you want older versions of the microservices, all binary packages are hosted at the [Metalnx page](https://bintray.com/metalnx) on Bintray. Click on the links to find older versions of [RPM](https://bintray.com/metalnx/rpm/emc-metalnx-msi) and [DEB](https://bintray.com/metalnx/deb/emc-metalnx-msi) packages.

# Releases
If you want to know what is new in each relase, check out all releases of this project [here](https://github.com/Metalnx/metalnx-msi/releases).

# Installing Metalnx Microservices
Now that all the dependencies are satisfied, we need to install the `metalnx-msi-plugins` package. This section explains how to install it on RPM and DEB-based platforms.

## Install `rpm`
In order to get the `metalnx-msi-plugins` package installed on CentOS, execute:

```bash
$ rpm -ivh --nodeps metalnx-msi-plugins-1.X.X-centos7.rpm	
```

Notice that the **--nodeps** option is used. It happens because the `libhts.so` is only used at runtime. We don't need to configure the `rpm` installation process to search on the linker directories.

## Install `deb`

In order to get the `metalnx-msi-plugins` package installed on Ubuntu 14, execute:

```bash
$ sudo dpkg -i metalnx-msi-plugins-1.X.X.deb
```

## Verifying installed files

Once installed, the `metalnx-msi-plugins` will copy all the shared objects implementations to the default iRODS microservices folder. To make sure the files have been copied to the target directory, `cd` to the `/var/lib/irods/plugins/microservices` directory and make sure you see the following files:

* `libmsiget_illumina_meta.so` 
* `libmsiobjjpeg_extract.so`
* `libmsiobjput_mdbam.so`
* `libmsiobjput_mdmanifest.so`
* `libmsiobjput_mdvcf.so`
* `libmsiobjput_populate.so`


# Using Metalnx Microservices

The microservices are triggered by file types during the **upload** function on the Metalnx UI. It means that you upload a file called `photo.jpg`, Metalnx will try to execute the `jpeg_extract` microservice to get metadata from the file. 

All the operations executed by the microservices are traceable by the iRODS logs. These logs can be accessed on the `/var/lib/irods/iRODS/server/log` directory and they have a name format `rodsLogs.YYYY.MM.DD`.

Notice that if your infrastructure contains multiple iRODS servers (iCAT and resources) the `metalnx-msi-plugins´ package **must** be installed in **all** of the servers. The microservices are executed locally on each one of the machines. It means that if a user uploads a file to a resource server and it does not have the Metalnx MSI package installed, the metadata extraction will fail. 
