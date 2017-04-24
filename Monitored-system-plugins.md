# Getting values from a monitored system 

A remote system sends monitor point values and alarms to the &brvbar;AS for processing. 
Retrieving such values must be done through the API that the remote system itself provides and closely depends on its architecture and middleware so it is not possible to provide a generic software tool that does the value retrieval for all the possible systems.
On top of that, some of the monitored system allows to deploy software, others only allow to poll for values, others only provide logs and so on. This means that for each monitored system the user must implement a way to collect monitor point values and alarms out of it.

The &brvbar;AS provides an API, in the `plugin` module, to
* filter monitor point values and alarms against noise
* send the values to the &brvbar;AS core for processing

## Filtering values

To ease the work of the developer, the API allows the developer to push the monitor point value or alarm when it is provided by the monitored system without cleaning for noise: the &brvbar;AS takes care of mitigating the noise by applying the user specified filter selected from a library of available filters.

## Sending monitor values to the &brvbar;AS core

A monitor point value or alarm, after being filtered, must sent to &brvbar;AS core on change or, if its values does not change, at the latest when a specified time interval elapses. The latter ensures that the source is still alive and the value up-to-date.

