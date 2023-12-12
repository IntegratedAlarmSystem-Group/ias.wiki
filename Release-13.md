# Installation

# Prerequisites

## Scala
Install scala 3.x from the operating system or from the [scala web site](https://www.scala-lang.org/download/3.3.1.html).
The latest version of scala, at the time of writing these notes, is 3.3.1.

Scala libraries are downloaded by gradle and installed together with other packages in the IAS_ROOT folder. 
Having a local installation might be useful for developing and debugging.

In these notes, we assume a local installation of scala to be in /opt/scala.

## Kafka
Download and install [kafka](https://kafka.apache.org). A local installation is useful as some IAS software delegates to kafka software.
A remote installation suffices to run the alarm system.

In these notes, we assume a local installation of kafka to be in /opt/kafka.

A basic configuration for kafka is provided by IAS: it is not suitable for running in operation but can be used for developing and debugging.