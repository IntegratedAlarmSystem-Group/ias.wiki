# Prerequisites

## Java
Java is needed to run the IAS. It can be installed from the operating system (i.e. apt/dnf/yum...).

At the time of writing, we install java v17.

## Scala
Install scala 3.x from the operating system or from the [scala web site](https://www.scala-lang.org/download/3.3.1.html).
The latest version of scala, at the time of writing these notes, is 3.3.1.

Scala libraries are downloaded by gradle and installed together with other packages in the IAS_ROOT folder. 
Having a local installation might be useful for developing and debugging.

In these notes, we assume a local installation of scala to be in /opt/scala.

## Python

python is usually already installed otherwise it must be installed from the operating system.
IAS needs python 3+.
Note that Python 3.12, at the time of writing, does not allow to build/deploy binaries of PySide6 GUIs because Nuitka on which pyside6-deploy depends has not yet been ported to python 3.12 (@see [Nuitka Issue#2433](https://github.com/Nuitka/Nuitka/issues/2433)).
The IAS does not need pyside6-deploy as the python GUI is not built as binary so you can safely use Python v3.12 with IAS.

## Kafka
Download and install [kafka](https://kafka.apache.org). A local installation is useful as some IAS software delegates to kafka software.
A remote installation suffices to run the alarm system.

In these notes, we assume a local installation of kafka to be in /opt/kafka.

A basic configuration for kafka is provided by IAS: it is not suitable for running in operation but can be used for developing and debugging.

## Other dependencies
- [confluent-kafka](https://github.com/confluentinc/confluent-kafka-python) is needed to connect to kafka from python; it can be installed with [pip](https://docs.confluent.io/kafka-clients/python/current/overview.html).
- [jep](https://github.com/ninia/jep) is required to execute python code from java. IAS 13 uses jep version 4.2.0: if you want to use another version, edit ``ias/CompElement/build.gradle.kts``
- [PySide6](https://pypi.org/project/PySide6/) is needed for python GUIs. Ensure to have PySide6 executable in the path

# Installation
The IasRoot of a IAS release is available on [github](https://github.com/IntegratedAlarmSystem-Group/ias/releases): to install it is enough to unzip the archive and setup the environment.
This installation is suggested for expert user as it did not show missing dependencies.

For less expert users of the IAS, we suggest to build the IAS from the sources that can be downloaded from the the [IAS releases page](https://github.com/IntegratedAlarmSystem-Group/ias/releases) on from the git url in [github](https://github.com/IntegratedAlarmSystem-Group/ias).

These notes show the steps to build the IAS from the sources, assuming they have been already downloaded.

## Environment

Before building and running IAS, ensure that the environment has the following variables (we suggest to have the environment variable set in `.bashrc` or `.bash_profile`.

| Variable   | Value     |
|------------|-----------|
| JAVA_HOME  | /usr/lib/jvm/java-17-openjdk-amd64 |
| SCALA_HOME | /opt/scala|
| KAFKA_HOME | opt/kafka |
| IAS_ROOT   | $HOME/IasRoot |

``JAVA_HOME`` depends on where it has been installed from the operating system tool. 
It varies depending on the linux distribution and other factors as such the usage of alternatives.

``IAS_ROOT`` is the folder where IAS binaries will be installed.

You might need to logout and login again after setting the defintion of these environment variable in `.bashrc` or `.bash_profile`.

## Build

The latest release is in the git master branch.
To build the sources execute:
```
> cd ias
> ./gradlew build install
```

## Post installation tasks

### Environment

Before running IAS, you need to source ``$IAS_ROOT/config/ias-bash-profile.sh``: we suggest to source by adding a line to `.bashrc` or `.bash_profile`.
Sourcing ``$IAS_ROOT/config/ias-bash-profile.sh`` shall generate an output like this:
```
Setting IAS environment...
IAS environment ready
  ROOT: /home/ubuntu/IasRoot
  LOGS: /home/ubuntu/IasRoot/logs
  TMP: /home/ubuntu/IasRoot/tmp
  CONFIG: /home/ubuntu/IasRoot/config
```

### Kafka

Starting with this release running zookeeper is not needed anymore as kafka has been updated to work without zookeeper.
The procedure described below assumes that you want to run kafka stand alone. 
If you prefer the old way then refer to the installation instruction of release 13.0.

If you do not already have a configuration for kafka, you can use the configurations provided by IAS:
```
>sudo su -
...
>cp $IAS_ROOT/config/kafka_kraft_server.properties /opt/kafka/config/kraft/server.properties
```

If you do not want to configure kafka and zookeper as linux services, a script helps running kafka:

```
>$IAS_ROOT/bin/startIasServices
Cleaning /var/lib/kafkadata...
Starting kafka...
Cluster ID: 3EZ-Zl4cQ3y5yhzhxbcYCg
metaPropertiesEnsemble=MetaPropertiesEnsemble(metadataLogDir=Optional.empty, dirs={/var/lib/kafkadata: EMPTY})
Formatting /var/lib/kafkadata with metadata.version 3.7-IV4.
Done
```
