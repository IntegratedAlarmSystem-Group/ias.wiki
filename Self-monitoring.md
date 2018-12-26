The IAS publishes alarms if one of each tool is dead. The detection of the malfunction in based on the HB: if a tool does not send the HB in time the monitoring tool sends an alarm.

In this version, alarms are published in the BSDB as if they were produced by plugins. It is not optimal and there is a follow up ticket [#138](https://github.com/IntegratedAlarmSystem-Group/ias/issues/148) to let the monitoring tool send alarms directly to the web server i.e. even if the BSDB does not work.

The monitoring tool can be started with a command line like:
`iasMonitor MonitorId -jcdb cdbPath -f ./config.json`
where 
- `MonitorId` is the ID of the monitoring tool, 
- `cdbPath` the path of the CDB if JSON implementation is in use 
- `-f` allows to pass the configuration file. If `-f` is not passed in the command line, the configuration is loaded from the CLIENT part of the CDB identified by the ID of the monitoring tool.