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
--------------------------------------

## Table of alarms (with Hector)

### Time

At the last meeting with Bernard and Emilio, we decided to remove the column with the times from the table.

Hector thinks, instead, that the time when an alarm is set or cleared can be useful to have in the detailed view.
Now we display the time when a message arrives and while this is very useful for developers and alarm system responsible, this is useless for operators. The fact that messages arrive in time is, in fact, already represented by the fact that an alarm is valid or invalid together with its color/display pattern.

The table should probably have a normal and a detailed view that shows more detailed information usually not very important. 

### Clear alarms

Does it make sense to show clear alarms? In the detailed view yes, but normally shall the table show unset alarms?
On the other hand automatically remove unset alarms does not tell that an abnormal situation has been fixed.

Unset alarms shall not be displayed unless they have been activated at a certain point in time (i.e. operators are very interested in catching the situation of a problem being solved).

Possible solution:
* at startup the table does not show unset alarms
* when an alarm is set, it appears in the table in red
* when an alarm in the table becomes green, it remains in the table (i.e. no action, just change of color as it is right now)
* the operator can press a dedicated button in the panel (to be added) to remove all and only the cleared (green) alarms

*Note*: the detailed table of alarms always shows all the alarms whatever state they have.

### Default order of alarms

1. SET not ACK on top
1. then SET ACK
1. then SET invalid

## Shelving

Shelving can be done on a single alarm.

It is already implemented in some operator panel. There is a field to add a comment but it is not mandatory so nobody adds comment.

We believe that the operator shall always add a comment when shelving an alarm with an explication of the reason.
For example if a sensor is broken an alarm can be shelved but then it must be recorded that the sensor is broken and an action to fix started.

When an alarm is shelved it is shown in green but with a different tonality then the normal greem (darker or lighter).
All other alarms dependent of this one, shall inherit the same color pattern.

## ACK

Mandatory: a message shall always be provided when acknowledging an alarm. The message is archived for future investigation and shall report the action started by the operator.

The discussion was about how to propagate the acknowledgment once an alarm is acknowledged by operators:
1. ack from the top: i.e. an ACK at the weather box will ack all the alarms in all the weather stations
1. ack from the bottom: i.e. ACK a wind of a weather station will propagate the ACK to higher levels unless another alarms forbids
1. ack in the middle: shall propagate bottom and up with the rules already described. Does it makes sense?

We agreed that ACK should be in the lower level i.e. the real reason of a problem like the wind.
Acknowledging from the top, in fact, increases the risk to ACK without fulling understanding the problem.

However what if there are many problems at the same time?
For example wind speed and temperature from 3 weather stations? In that case the operators must ACK 2*3=6 alarms providing a message each time. During high load it is not desirable.

I propose that when Acknowledging from top down, the panel shall present a dialog that reports all the alarms that will be acknowledged and a text filed for the unique message provided by the operator. In this way this panel will show each problem and the operator selects what to ACK.