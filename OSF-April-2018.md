# Tasks
* Show actual status of the IAS at the operators and collect feedback
  * discuss with Hector the default ordering of alarms in the table [#21](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/21)
* Present the tool to developer?
* ~~Talk with Tzu about handover and testing of the IAS~~: I had been told that Tzu was at the OSF but he went in SCO already before I arrived
* Check the view of operators regarding ACK and shelve


## Next alarms 
* Emilio gave me the specifications for the next plugin: start getting data from the utility modules
  * How to get data out of ACS 
  * How to deal with relocation of antenna from one APE to another while connecting to the utility module?

## Weather station alarms
* Change the configuration of the IAS for the weather station with the DelayedAlarmTF 

## Work log
* By talking with operator I realized that sending of emails by the IAS has not yet been implemented It is one requirement of the IAS: [Issue #94](https://github.com/IntegratedAlarmSystem-Group/ias/issues/94) to follow up in the core
--------------------------------------
Time: we decided to remove from the table
Hector thinks instead that the time when an alarm is set or cleared can be useful in the detailed view Now we display the time when a message arrives and this is useless
Does it make sense to show clear alarms? In the detailed view yes but normally? We can think to implement a command in the panel that removes unset alarms from the table
There are cases like the visual inspection to clear an alarms that cannot be done by the system: the inspection is communicated to the operator that clear the alarm. In the [weather web page](http://weather.aiv.alma.cl/) there is a ACk button that the supervisor at the AOS presses when the inspection is done
Shelving shall we force operators to add a message? It can be useful to record the reason