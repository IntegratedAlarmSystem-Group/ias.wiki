This page describes how to build the &brvbar;AS from the command line.
The steps reported below are for v12+; you can find the instruction for or older versions (i.e. before v12) in [[How-to-build-an-older-release]].

&brvbar;AS has been tested in the ubuntu and fedora core linux distributions.

# Prerequisite

The following are needed to build the &brvbar;AS from github sources:
- clone &brvbar;AS from github: `git clone https://gitlab.com/acaproni/homecockpit.git`
- checkout the version to build from the [&brvbar;AS releases](https://github.com/IntegratedAlarmSystem-Group/ias/releases): for example `git checkout tags/v12.0 -b release/Release12.0` 
- download and install [apache kafka](https://kafka.apache.org): we install kafka in `/opt` but it is not mandatory. The version of kafka to install can be found in `ias/settings.gradle.kts`
- define the `KAFKA_HOME` environment variable to the folder where you installed kafka for example `/opt/kafka` 
- java sdk (v11+, openjdk 11 recommended) must be installed from the operating system
- define the `JAVA_HOME` environment variable to the folder where jdk has been installed, for example `/etc/alternatives/java_sdk`
- ensure python v3 is installed from the operating system
- download and install [scala](https://www.scala-lang.org): we install scala in `opt` but it is not mandatory. The version of scala to install must be equal or greater than the one in `ias/settings.gradle.kts`
- define the `SCALA_HOME` environment variable to the folder where scala has been installed, for example `/opt/scala`
- install [jep](https://github.com/ninia/jep) 
- define the `IAS_ROOT` environment variable to the path of an empty folder where the binaries will be installed
- source `ias/Tools/config/ias-bash-profile.sh`

Preparing the environment is usually delegated to `.bash_profile` or `.bashrc` like for example:
```
# User specific environment and startup programs
export SCALA_HOME=/opt/scala
export JAVA_HOME=/etc/alternatives/java_sdk
export KAFKA_HOME=/opt/kafka

export PATH=$PATH:$SCALA_HOME/bin

export LD_LIBRARY_PATH="/usr/local/lib64/python3.6/site-packages/jep:$LD_LIBRARY_PATH"

export IAS_ROOT=$HOME/IasRoot

. ias-bash-profile.sh
```

# Build system

&brvbar;AS uses [`gradle`](https://gradle.org) to build the sources: there is no need to install gradle as `gradlew` is part of the sources

To build and install &brvbar;AS in `IAS_ROOT`:
```
>cd ias
>./gradlew build install
```

## &brvbar;AS module structure and build process details

&brvbar;AS sources are composed of a main project, `ias` and many subproject.
The build is orchestrated by a gradle kotlin plugin (org.eso.ias.build.plugin) whose sources are in `ias/buildSrc`; the usage of the plugin is transparent during the build process.

All the sources files in a subproject are in the `src/main` or `src/test`: those folders contain a subfolder for each programming language of the subproject for example `src/main/scala` or `src/main/python`. &brvbar;AS supports java, scala, python. 

The structure of a module is fixed. To create a new module, use `iasCreateModule.py` with the name of the module. The script creates all the folders and add the LGPL v3 license file.

The structure of a module is defined in the `FoldersOfAModule.template` template files in that changing the name and position of the folders can be done by customizing the template without any change in the `iasCreateModule.py` script.

`src/main` contains the sources of the module in one folder for each supported programming language. Python scripts go in the `python` folder while python modules go in a sub folder of the `python` folder itself.

The `src/main/resources` contains files to be added to the jar during the build, like xml configuration files. The path given in `resources` is preserved in the jar file.

Sub-project building customization is given in `<SubProject>/build.gradle.kts`.

`src/test` folders contain source for testing and a [[configuration database|ConfigurationDatabase]] to be used for testing, if needed.
Test sources are built by the gradle build task

External jars are downloaded and from maven and installed in `$IAS_ROOT/lib/ExtLibs` during the build.
The dependency of the sub-project from third-party jars is defined in `<SubProject>/build.gradle.kts`, the version of third party tools shared between sub-projects is defined in `ias/settings.gradle.kts`.

The build kotlin plugin generates a `<SubProject>/build` forlder during the build of a sub-project.The folder contains all the atrifacts produced by the sub-project, including third-party jars downloaded from maven.
Python scripts can coverted to executable without the .py extension and put in in `build/bin`.
Python modules can be found in `lib/python3.xx/site-packages/`.

`<SubProject>/config` contains configuration files.

To build a sub-project execute the followings:
```
>cd SubProject
>../gradlew build
```

Tests shall be run from the root of a sub-project:
```
>cd SubProject
>src/test/runTests.sh
```
or 
```
>cd SubProject
>../gradlew iasTest
```

The latter is suggested as it builds the sources and takes care of all the dependencies before running the tests.

## Customization of the build of a sub-project

The build settings of each sub-projects goes in `<SubProject>/build.gradle.kts`.
It includes the &brvbar;AS plugin for the build and the plugins for the all the programming languages used by the sub-project but plugin that is entirely handled by the &brvbar;AS plugin.
For example:
```
plugins {
    scala
    java
    `java-library-distribution`
    id("org.eso.ias.build.plugin")
}
```

Dependency from other sub-project and third-party tools is as in the following example: 
```
dependencies {
    val g = project.gradle
    if (g is ExtensionAware) {
      val extension = g as ExtensionAware
      implementation(extension.extra["scala-library"].toString())
      implementation(extension.extra["scalatest"].toString())
      ...
      implementation("com.datastax.cassandra:cassandra-driver-core:3.6.0")
    }

    implementation(project(":Tools"))
    implementation(project(":Cdb"))
}
```

Global dependency from external tools are taken from extensions.extra (and defined in `ias/settings.gradle.kts`) while third-party tools used exclusively by a sub-project are specified in `<SubProject>/build.gradle.kts`