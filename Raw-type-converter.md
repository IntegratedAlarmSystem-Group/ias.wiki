# Raw type converter

Raw monitor points and alarms retrieved by heterogeneous monitored systems needs to be converted in the proper &brvbar;AS data type to be processed by the core.
Converters are stand alone software tools that consists of a loop that repeats the same sequence of actions:
* read a value received from one plugin
* covert the value in the proper &brvbar;AS data type
* inject the value in the core for processing

The conversion phase needs to get, from the configuration database, the type of the data to convert from its identifier.