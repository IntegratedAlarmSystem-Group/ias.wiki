Monitor point values and alarms are collected from the remote monitored system by plugins and sent to the back stage database (BSDB) of the integrated alarm system. 
Such values are converted to the datatype used by the core of the IAS before being digested by ASCEs and DASUs.

Monitor point and values produced by plugins and those produced by ASCEs and DASUs are sent around as JSON formatted strings. 

The format of the JSON strings sent by plugins and those circulating into the BSDB are different as they cover different purposes.

# Data from plugins

The monitored software system collects samples of the monitor point values and alarms and submits such values to the plugin. 
The collected samples are codified to [MonitorPointData](https://github.com/IntegratedAlarmSystem-Group/ias/blob/master/plugin/src/java/org/eso/ias/plugin/publisher/MonitorPointData.java) for sending to the core.
The `MonitorPointData` contains a set of timestamps to follow the production of the value and the identifiers of the value, the plugin and the monitored system to be able to understand from where the values comes.
The value of the monitor point or alarm is serialized to a String and will be translated in the proper type (for example a double) by the core.

# Data inside the core

Data circulating inside the core of the IAS are formatted as the generic java [IASVAlue&lt;T&gt;](https://github.com/IntegratedAlarmSystem-Group/ias/blob/master/BasicTypes/src/java/org/eso/ias/prototype/input/java/IASValue.java).
For each of the supported type there is also a dedicated java type the extends the `IASValue`.
For example for the type long, i.e. a `IASValue&lt;Long&gt;`, there is a [IasLong](https://github.com/IntegratedAlarmSystem-Group/ias/blob/master/BasicTypes/src/java/org/eso/ias/prototype/input/java/IasLong.java) type that is not generic.

`IASValue&lt;Long&gt;` has a property of type [IASTypes](https://github.com/IntegratedAlarmSystem-Group/ias/blob/master/BasicTypes/src/java/org/eso/ias/prototype/input/java/IASTypes.java) that allows to translate the string in the proper java/scala type at runtime.
At the present, the IAS supports basic java types plus a [alarm type](https://github.com/IntegratedAlarmSystem-Group/ias/blob/master/plugin/src/java/org/eso/ias/plugin/AlarmSample.java) for sending alarms.
