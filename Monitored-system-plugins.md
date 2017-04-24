# Getting values from a monitored system 

A remote system sends monitor point values and alarms to the &brvbar;AS for processing. 
Retrieving such values must be done through the API that the remote system itself provides and closely depends on its architecture and middleware so it is not possible to provide a generic software tool that does the value retrieval for all the possible systems.
On top of that, some of the monitored system allows to deploy software, others only allow to poll for values, others only provide logs and so on. This means that for each monitored system the user must implement a way to collect monitor point values and alarms out of it.

The &brvbar;AS provides an API to
* filter monitor point values and alarms against noise
* send the values to the &brvbar;AS core for processing

## Filtering values

## Sending monitor values to the &brvbar;AS core