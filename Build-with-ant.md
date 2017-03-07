# Build system.

`ant` is the tool used to build, &brvbar;AS provides a script to be used while writing of the `build.xml` files of each modules. The purpose of the script is, from one side, to shorten and simplify the build configuration of each module and from the other side, to ensure that all the builds and folders are consistent along the project.

Each `build.xml` in the &brvbar;AS must include the build script, `CommonAnt.xml` and invoke the targets it provides for cleaning, building and installing.

## &brvbar;AS module structure

All the sources files are in the `src` or `test` folder of the module depending on the programming language. &brvbar;AS supports java, scala, python scripts and python modules. 

The structure of a module is fixed. To create a new module, use `iasCreateModule.py` with the name of the module. The script creates all the folders and add the LGPL v3 license file.

The structure of a module is defined in the `FoldersOfAModule.template` template files in that changing the name and position of the folders can be done by customizing the template without any change in the `iasCreateModule.py` script.

The following is the structure of a &brvbar;AS module name `iasmodule`:
```
iasmodule
 +| src
   +| scala
   +| java
   +| python
   +| resources
    | build.xml
  +| test
   +| scala
   +| java
   +| python
   +| resources
    | build.xml
   +| cdb
     +| Supervisor
     +| Dasus
     +| Asce
     +| Iasio
 +| extTools
 +| bin
 +| lib
   +| python
   +| ExtTools
 +| classes
 +| config
 +| logs
```

 

 
