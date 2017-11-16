Monitor point values and alarms are collected from the remote monitored system by plugins and sent to the back stage database (BSDB) of the integrated alarm system. 
Such values are converted to the datatype used by the core of the IAS before being digested by ASCEs and DASUs.

Monitor point and values produced by plugins and those produced by ASCEs and DASUs are sent around as JSON formatted strings. 

The format of the JSON strings sent by plugins and those circulating into the BSDB are different as they cover different purposes.

# Data from plugins

The monitored software system collects samples of the monitor point values and alarms and submits such values to the plugin. 
The collected samples are codified to [MonitorPointData](https://github.com/IntegratedAlarmSystem-Group/ias/blob/master/plugin/src/java/org/eso/ias/plugin/publisher/MonitorPointData.java) for sending to the core.