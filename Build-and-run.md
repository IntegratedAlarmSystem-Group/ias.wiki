# How to build and run the &brvbar;AS

This twiki pages explains how to install and run the &brvbar;AS after you checkout the sources from the repository.

## Prerequisites

&brvbar;AS is built on Fedora core 40, 64bit, at the time of writing.

### Dependencies

The following tools must be installed on the linux box:
* java jdk 21 (at the present we adopt [OpenJDk](http://openjdk.java.net/))
* python 3.x
* [apache kafka](https://kafka.apache.org/)
* [jep](https://github.com/ninia/jep/wiki/How-Jep-Works) if you want to write transfer functions in the python programming language
* [confluent kafka python](https://github.com/confluentinc/confluent-kafka-python) to use IAS kafka clients for python

### Environment

The `IAS_ROOT` environment variable must be set to a folder to let the build succeed. This folder is the integration area where the build process installs the libraries (jars and python). The structure of the folder is generated at build time.

Before building the sources or running the IAS, you must source the `ias-bash-profile.sh` that you can find in `Tools/config`

To build the &brvbar;AS, cd into the `ias`  folder, checked out by github, and launch `./gradle build`. It will go through all the source modules, build and install all the atrifacts in the integration area.

### Installation of kafka

For the installation of kafka refer to the [kafka documentation](https://kafka.apache.org/documentation/). Configuration files are provided in [`Tools/config`](https://github.com/IntegratedAlarmSystem-Group/ias/tree/develop/Tools/config) for the single-server use case we use for development.

For performance reasons, kafka must be depoloyied in a high speed, low latency hard disk installed in the server. Remotely mounted folders must not be used. The biggest amount of RAM in the server the better as kafka largely uses available RAM to improve performances.

The BSDB is composed of several kafka queues and having kafka running is a prerequisite: Kafka server must be started before running any other tool of the &brvbar;AS.

There is no need to shutdown kafka after shutting down &brvbar;AS components like converters and Supervisors: kafka is a daemon service always running and ready to support communications of the core.

All the monitor points and alarms as well as the heartbeats are pushed in the BSDB as human readable JSON strings to ease debugging.

## How to run the tests

Each IAS module has (or should have) tests associated with it. Unit and integration tests are in the `src/test` folder of each module and they serve to check the correctness of the code and as examples so we kindly suggest you to look at the tests to see how the code in the `src/main` folder is supposed to work and be used.

To run the unit tests of a module, go into the root folder of the module and run `runTests.sh`. Unit tests do not need kafka.
To run the integration tests of a module, execute `runIntTests.sh`.

IAS uses [ScalaTest](http://www.scalatest.org/) for scala tests, [junit](http://junit.org/junit4/) for java and unittest for python.

## Run the &brvbar;AS

Prerequisite to run the &brvbar;AS:
* A running instance of kafka
* IAS built and installed in the `IAS_ROOT`
* the IAS environment set (source `ias-bash-profile`)
* Run the plugins (for testing you can use the `DummyPlugin` or the `MultyDummiPlugin` in the contrib repo)
* Properly configure the CDB with the Supervisors, DASUs and ASCEs to deploy
* start the converter: `iasConverter ConverterID -jcdb /usr/src/cdb/ -Dorg.eso.ias.converter.kafka.servers=${KAFKA_SERVER}:9092`
* start the Supervisor: `iasSupervisor SupervisoID -jcdb /usr/src/cdb/ -Dorg.eso.ias.kafka.brokers=${KAFKA_SERVER}:9092`
* start optional core components like the web server sender (mandatory to have alarms displayed in the browser), the email sender, the LTDB feeder 

To check if the &brvbar;AS components are running and producing monitor points and alarms you must check what is pushed in the BSDB with the `iasLogDumper`

## Stop the &brvbar;AS

The IAS is designed in such a way that each part can be stopped and restarted independently. 
Stopping a Supervisor will kill all the DASUs and ASCEs deployed into it and the alarms they produce will be marked invalid in the panels. If the Supervisor is started again, it will restart all the DASUs and ASCEs and after few moments all the alarms they produce will appear valid in the panels.

To stop the &brvbar;AS you need to kill the Supervisors, converters and optional components or their docker containers. &brvbar;AS core components catch the kill signal and free the allocated resources before termination.

Plugins must also be killed or their containers terminated.

## Change of CDB configuration

&brvbar;AS components read the configuration only once at start time: changing the CDB requires to restart all affected core components.
* Converter: need to be restarted if the definition of a IASIO has been changed in the CDB.
* Supervisor: need to be restarted if the change in the configuration affects the inputs of the DASUs/ASCEs or the output they produce; changes in the properties or the class of the TF executed by ASCEs needs a restarting of the Supervisor as well
* restarting optional tools depends on what they do and we cannot give a rule here. However, the IAS is designed so that each part can be shut down and restarted independently without affecting the others. 

Note that the configuration of plugins is not part of the CDB: no need to restart the plugins after changing the CDB.

As a rule of thumb: if ensure restart everything!

## Change of transfer function

Changing the code of a TF or its configuration in the CDB is effective only after restarting the Supervisor where is deployed the ASCE that executes the transfer function. Also note that the same TF can be run by several ASCEs.
Changing the TF means: a change of the java/scala class to load, the source code, the properties passed to the ASCE. Needless to say that changing the source requires a build.