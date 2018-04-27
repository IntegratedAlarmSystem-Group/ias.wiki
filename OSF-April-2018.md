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
* weather
  * the weather [web page](http://weather.aiv.alma.cl/) has a column titled status that does not report the status of the device but is related to the Visual Insepction Required (VIR). When the wind becomes very high (30?) a visual inspection is required before using the antennas. The supervisor is responsible to do the inspection then he notifies the event by pressing the link [ACK VIR alarm](http://weather.aiv.alma.cl/all/vir_ack.php) in the weather page
  * lines in red means that a device is powered off i.e. it is not an alarm!
  * cells marked _nan_ mean that a device is not available for example MeteoItinerant only has wind sensors but not temperature neither humidity

## Meeting with Hector (27/04/2018)
* [ACK](https://ictwiki.alma.cl/twiki/bin/view/Management/ACK)
* [Shelve](https://ictwiki.alma.cl/twiki/bin/view/Management/Shelve)
* [Table of alarms](https://ictwiki.alma.cl/twiki/bin/view/Management/TableOfAlarms)
