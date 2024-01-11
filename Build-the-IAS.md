The following wiki describe the build and installation for release 13+: https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-13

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

Gradle downloads external jars from maven and installes in `$IAS_ROOT/lib/ExtLibs`.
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