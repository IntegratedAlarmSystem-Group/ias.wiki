# Introduction

This wiki page describes all the steps to install and run the IAS with CentOS 8. 
Upgrading of operating systems and tools (jdk, python, scala, kafka...) will be delivered with release 12. 
Here we describe also the porting of the software to the new versions of the tools.

# Centos 8.x virtual machine

We downloaded a new clean VirtualBox virtual machine from [linuxvmimages](https://www.linuxvmimages.com/images/centos-8/) with graphical support needed to run the IDE. Read the [instructions](https://www.linuxvmimages.com/how-to-use/how-to-import-vm-images-in-virtualbox/) to import the OVA in VirtualBox.

Before running the virtual machine set 2 network adapters: host-only and NAT. After starting the appliance, check that all the networks are connected then, as root, update the operating system and reboot.

The virtual appliance has gnome graphic environment but it is a minimal installation.

It is recommended to install the  Extra Packages for Enterprise Linux (EPEL): ```dnf install epel-repo```.

# Required tools

We install al the required tools from the dnf repos whenever possible. If a tool needs to be installed manually, we will install it in ```/opt```.

* operating system tools
  * yum-utils (optional)
* building tools (optional, if you want to build the IAS from the sources)
  * git (if you want to build the IAS)
  * [Gradle](https://gradle.org/) build tool (ant has been replaced by Gradle because ant does not support scala compilation since scala version 2.13)
* java
  * Open JDK 11.x: as root: ```dnf install java-11-openjdk```  and ```dnf install java-11-openjdk-devel```
* python
  * python v3.6.8 is already part of the operating system
    * there is no symbolic link/alias to ```python```: you have to customize the system to invoke python3 as ```python``` for example setting an alias in ```.bashrc``` or setting ```alternatives``` with ```alternatives --set python /usr/bin/python3```
    * repeat the same procedure for ```pip3``` 
* scala (the version in the repository is 2.10.0 that is too old for the IAS: we install a version from scala-lang website)
  * download scala 3.1.x binaries from [scala-lang](https://www.scala-lang.org/download/)
  * uncompress the archive in ```/opt```
  * update the ```PATH``` environment variable in the ```.bash_profile```
* kafka
  * download the [kafka](https://kafka.apache.org/) version for scala 2.13 (3.1.0 as of today)
  * uncompress the archibe in ```/opt```

# Build the IAS

If you do not want to build the IAS but only run it, you can skip this step and install the jars provided for the IAS [release 12](https://github.com/IntegratedAlarmSystem-Group/ias/releases).

## Environment variables

The following environment variables must be set before building the IAS
* ```JAVA_HOME```
* ```JRE_HOME```
* ```SCALA_HOME```
* ```IAS_ROOT```: the root of IAS where the jars are installed

## Build process
* clone the IAS repo from [github](https://github.com/IntegratedAlarmSystem-Group/ias)
* ```cd ias```
* prepare the environment sourcing ```ias/Tools/config/ias-bash-profile.sh```
* run ```./gradlew build install```

Gradle will download and install all the required java packages from maven repository.

# Changes from previous version
* the structure of ```$IAS_ROOT/lib``` has been changed:
  * IAS jar files are installed in ```$IAS_ROOT/lib```
  * IAS external jar files are installed ```$IAS_ROOT/lib/ExtLibs```
  * python files are installed in ```$IAS_ROOT/libb/python3.6/site-packages```
* python 3 is invoked as ```python3``` to avoid confusion with other installed versions of python
* it is not needed anymore to set the programing language in the ```iasRun``` command (i.e. ```-l|--language``` command line parameter must not be used)