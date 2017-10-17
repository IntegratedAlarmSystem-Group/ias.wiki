# Raw type converter

Raw monitor points and alarms retrieved by heterogeneous monitored systems needs to be converted in the proper &brvbar;AS data type to be processed by the core.
Converters are stand alone software tools that consist of a loop that repeats the same sequence of actions:
* read a value received from plugins
* covert the value in the proper &brvbar;AS data type
* inject the value in the core for processing

The conversion phase needs to get, from the configuration database, the type of the data to convert from its identifier.

In the actual implementation, the converter reads from the CDB and keeps in memory the configuration of all the IASIOs. 
However, for each IASIO it saves in the cache only the fields it needs for the conversion.
This implementation could not be optimal depending on the number of IASIOs in the CDB, in that case we will need to implement some strategy to save memory.

The object to get raw data from plugins and send the converted values to the core and the object to read the CDB are injected at startup: dependency injection (DI) is handled by [spring](https://spring.io/) with annotations.
The DI configuration is provided by the `ConverterConfig` java class.
For testing purposes you have to provide your own config and initialize the mock objects as done in `Converter#main(String[])`.

## Getting data from plugins

Objects implementing `RawDataReader`interface provides `MonitorPointData`objects published by plugins to the converter.

## Translation

The translation of `MonitorPointData` objects received by plugins into IAS data type is performed by objects implementing the `ConverterEngine` interface.
The conversion requires to 
* convert the stringified value of the monitor point or alarm in the proper object type for the core of the IAS
* build the `fullRunningID` of the monitor point or alarm

## Publishing to the core of the &brvbar;AS

The final step of the converter is publishing values to the core of the &brvbar;AS.
The `CoreFeeder` interface defines a `push(..)` method for sending data to the core. 
The purpose of the interface is to be able to select the best publishing mechanism without changing the core.

There are several implementation of the interface that provides different publishing mechanisms:
* `ListenerPublisher`: sends values to a listener, useful for testing;
* `KafkaPublisher `: sends the monitor point values and alarms to a kafka queue

---------

# Using [kafka streams](https://kafka.apache.org/0110/documentation/streams/tutorial)

The converter basically transforms the input JSON string (representing a MonitorPointData) in another JSON string (representing a IASValue) i.e. something like
``iasValuJsonString = transform(monitorPointDataJsonString)``

The actual version of the converter does not cope with the concept of stream but is structured in a more traditional way:
* poll for the next json string
* build a ``MonitorPointData``, mpd, out of the received json string
* build a ``IASValue<?>``, iasVal
* serialize iasVal into a json string
* send the json string to the core

Kafka streams makes this concept fairly easy with something like:
```
KStream<String, String> source = builder.stream("plugin-input-stream");
source.flatMapValues(value -> transformvalue)).to("ias-core-stream")
```

We want to
1. let the converter use kafka streams
1. be able to replace kafka streams with another technology without the need to change the code

The latter point is particularly useful for testing without the need to have a kafka server available but it can also be useful if, in future, we want to replace kafka with some other more promising technology.

We have created a new feature branch for that, ``KafkaConverter`` and the idea is to first change the converter to use kafka streams and later on make it more generic t be used with some other technology.


| Property | Default value | Type | Meaning |
| -------- | ------------- | ---- | ------- |
| org.eso.ias.converter.identifier | | String | The unique identifier of the converter |
| org.eso.ias.converter.kafka.servers | | String | Kafka servers and ports |
| org.eso.ias.converter.kafka.inputstream | PluginsKTopic | String | The topic wher plugins pushes monitor points and alarms |
| org.eso.ias.converter.kafka.outputstream | IasCoreKTopic | String | The topic to send values to the core of IAS |
