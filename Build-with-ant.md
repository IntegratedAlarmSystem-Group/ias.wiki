# Build system.

`ant` is the tool used to build, &brvbar;AS provides a script to be used while writing of the `build.xml` files of each modules. The purpose of the script is, from one side, to shorten and simplify the build configuration of each module and from the other side, to ensure that all the builds and folders are consistent along the project.

## Presequisite

Each `build.xml` in the &brvbar;AS must include the build script, `CommonAnt.xml` and invoke the targets it provides for cleaning, building and installing.

 
