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
  * download scala 3.x binaries from [scala-lang](https://www.scala-lang.org/download/) (v3.2.1 as of today)
  * uncompress the archive in `/opt`
  * update the `PATH` environment variable in the `.bash_profile`
* kafka
  * download the [kafka](https://kafka.apache.org/) version for scala 2.13 (3.3.1 as of today)
  * uncompress the archive in `/opt`

## Enviroment
* Setup the environment variables
    * `IAS_ROOT`: the folder where IAS binaries and configuration files are installed (the IAS_ROOT can be downloaded from [github](https://github.com/IntegratedAlarmSystem-Group/ias/releases))
    * `KAFKA_HOME`: the folder where kafka has been installed
    * `JAVA_HOME`: the folder where java has been installed
* source `ias/Tools/config/ias-bash-profile.sh`

## Changes from previous version
* no need to define `JRE_HOME` environment variable
* the structure of `$IAS_ROOT/lib` has been changed:
  * IAS jar files are installed in `$IAS_ROOT/lib`
  * external jars are installed `$IAS_ROOT/lib/ExtLibs`
  * python files are installed in `$IAS_ROOT/lib/python3.x/site-packages`
* python code is invoked as `python3` to avoid confusion with other installed versions of python
* it is not needed anymore to set the programming language in the `iasRun` command: `-l|--language` command line parameter must not be used
* the struct of the modules of the sub-projects has been changed to adhere to gradle standards