# Introduction

This wiki page describes all the steps to install and run the IAS. 
Upgrading of operating systems and tools (jdk, python, scala, kafka...) will be delivered with release 12. 
Here we describe also the porting of the software to the new versions of the tools.

## Required tools

Required tools are installed through operating system tools like `dnf` or `apt`. Release 12 has been tested with Centos and Ubuntu.
Tools that require a manual installation will be put in ```/opt``` but you can freely choose a different folder.

The following tools must be installed
* JDK 11.x: we use the open jdk distribution
* python v3.6 is normally part of the operating system (IAS run python by using the `python3` in bash)
* scala must be installed only if you need to build the sources 
  * download scala 3.x binaries from [scala-lang](https://www.scala-lang.org/download/) (v3.2.0 as of today)
  * uncompress the archive in `/opt`
  * update the `PATH` environment variable in the `.bash_profile`
* kafka
  * download the [kafka](https://kafka.apache.org/) version for scala 2.13 (3.3.1 as of today)
  * uncompress the archive in `/opt`

## Enviroment
* Setup the environment variables
    * `IAS_ROOT`: the folder where IAS binaries and configuration files are installed (the IAS_ROOT can be downloaded from [github](https://github.com/IntegratedAlarmSystem-Group/ias/releases))
    * `KAFKA_HOME`: the folder where kafka has been installed
* source `ias/Tools/config/ias-bash-profile.sh`

## Build process
* clone the IAS repo from [github](https://github.com/IntegratedAlarmSystem-Group/ias)
* `cd ias`
* prepare the environment sourcing `ias/Tools/config/ias-bash-profile.sh`
* run `./gradlew build install`

Gradle will download and install all the required java packages from maven repository.
Binaries and configuration files will be installed into the `$IAS_ROOT`

# Changes from previous version
* no need to define `JAVA_HOME` and `JRE_HOME` environment variables
* the structure of `$IAS_ROOT/lib` has been changed:
  * IAS jar files are installed in `$IAS_ROOT/lib`
  * external jars are installed `$IAS_ROOT/lib/ExtLibs`
  * python files are installed in `$IAS_ROOT/lib/python3.x/site-packages`
* python 3 is invoked as `python3` to avoid confusion with other installed versions of python
* it is not needed anymore to set the programing language in the ```iasRun``` command (i.e. `-l|--language` command line parameter must not be used)