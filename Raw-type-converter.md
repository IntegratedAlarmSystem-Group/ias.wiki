# Raw type converter

Raw monitor points and alarms retrieved by heterogeneous monitored systems needs to be converted in the proper &brvbar;AS data type to be processed by the core.
Converters are stand alone software tools that consists of a loop that repeats the same sequence of actions:
* read a value received from one plugin
* covert the value in the proper &brvbar;AS data type
* inject the value in the core for processing

The conversion phase needs to get, from the configuration database, the type of the data to convert from its identifier.

In the actual implementation, the converter reads from the CDB and keeps in memory the configuration of all the IASIOs. 
However, for each IASIO it saves in the cache only the fields it need fro the conversion.
This implementation could not be optimal depending on the number of IASIOs in the CDB, in that case we will need to implement some strategy to save memory.

The object to get raw data from plugins, teh one to read the CDB and the one to feed the IASIO to the core of the alarm system are injectd at startup: dependency injection (DI) is handled by [spring](https://spring.io/) with annotations.
The DI configuration is provided by `ConverterConfig`.
For testing purposes you have to provide your own config and initialize the mock objects as done in `Converter#main(String[])`.