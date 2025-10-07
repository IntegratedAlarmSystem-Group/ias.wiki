# Integrated Alarm System

## General information

The [Integrated Alarm system](https://integratedalarmsystem-group.github.io/) (&brvbar;AS or IAS) is an open source project developed at the [European Southern Observatory](http://www.eso.org) for the [Atacama Large Millimiter/submillimiter Array](http://www.almaobservatory.org/).

The &brvbar;AS is open source, released under the [LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.en.html) license.

## What is the IAS?

The IAS is a distributed software system that gets data points from a monitored system (an observatory or a plant for example) and generates alarms when abnormal conditions are detected.
The purpose of the alarm system is to notify the user of abnormal situations so that they can easily found the root cause of a cascade of problems.

The data points are provided to the alarm system by a set of plugins plugins. 
Example of plugins are processes getting node values from an OPC-UA server or processing getting values from a MODUBUS server.
The alarm system processes the data provided by the plugins and generates (sets) alarms when the data shows an abnormal situation; in the same way if the data shows that the abnormal situation has been fixed, the IAS clears the alarms. 
In the context of the IAS, the code that detects abnormal and normal (nominal) situations is called Transfer Function (TF): each TF gets data point in inputs and produces an alarm that can be clear or set.

There is no command to send to the alarm system to let it generate an alarm: alarms are only set and clear by the alarm system by applying TFs to the values provided by the plugins.
IN this way the alarms always reflect the situation of the monitored system.

To browse the alarm, the IAS provides a simple GUI in form of a table.

The picture below shows an high level view of the IAS. Two plugins get data point from a OPC and a modbus server respectively. The plugins sends the data point to the IAS that process them with 2 transfer function each of which produces an alarm (that can be set or clear).
Finally the alarms is shown to the user in a simple GUI.

<img width="272" height="555" alt="IASHighLevelDesc" src="https://github.com/user-attachments/assets/a178faa2-7b4f-4abc-b6ec-1000a48cf20a" />

## What is NOT the IAS?

The alarm system is not a process that performs actions to resolve abnormal situations. 
The purpose of the alarm system is only to show abnormal situations to the users.

### What is needed to produce an alarm

The following must be provided in order to let the IAS able to produce alarms from sources (OPC and modbus in our example):
- plugins: executables that gets data points from the servers and sends them to the alarm system
- transfer functions to let the IAS able to process the values received from the plugins and generate alarms
- alarm system configuration

The IAS allows to write plugins in python and java providing a framework to easily interface with the alarm system so that developer can focus on getting data values for their sources.

The IAS provides a set of reusable transfer functions that can be used by just configuring them.
As an example, the IAS provides a TF to generate an alarms if a value becomes greater or lower than a given threshold.
Developers can write additional TFs in python, scala or java to process the inputs in the most appropriate way for their environment.

The TFs are not processes, but are executed inside IAS software tools called Alarm System Computing Elements (ASCE) that, in turn run into Distributed Alarm System Units (DASU).

Finally, the IAS configuration must be provided with a set of text files (yams of json) to put all together.
For example the configuration must describe the expected data values produced by the plugins, the alarms produced by the TF, which ASCEs and DASUs runs the TFs.

### What is an alarms

An alarm is a notification to the user that an abnormal situation has been detected in the monitored system: the user is expected to take counter-actions to resolve the problem. 
A problem that does not require an intervention from the user is not an alarm and shall not be shown to the user to avoid distracting during operations.

When an abnormal situation is detected, the alarm system sets the related alarm; when the monitored system returned in a nominal state, the alarm system clears the alarm.

Each alarm has a priority, one between LOW, MEDIUM, HIGH and CRITICAL. 
The priority reflects the entity of the problem and the urgency for the operator to start the counter-action.

An alarm has an Acknowledge flag to notify the operator if it is a new alarm or one alarm that he as already received. 
This flag allows the operator to focus on new events.
When the operator gets an alarm and starts the counteraction, he is expected to acknowledge the alarm. 
The acknowledgement is normally done through a GUI and the event stored in a database.

The alarm is implemented with the state machine below:

<img width="611" height="581" alt="AlarmState" src="https://github.com/user-attachments/assets/e4cc9922-c4fc-4ff8-89c2-4614c000e6da" />

## Developer notes

To install and run the &brvbar;AS, (versions before and including 11.2) read the [[installation howto|Build-and-run]] wiki. 
From release 12 onward, the &brvbar;AS runs with new versions of the tools. 
The porting effort as well as the guide for installing and running &brvbar;AS with the new operating system can be found [here](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-12).

Support to developers and users will be offered in the [wiki pages](https://github.com/IntegratedAlarmSystem-Group/ias/wiki):
* API of the latest release:
  * [javadoc](https://integratedalarmsystem-group.github.io/apidocs/java/index.html) 
  * [scaladoc](https://integratedalarmsystem-group.github.io/apidocs/scala/index.html) 
  * [pydoc](https://integratedalarmsystem-group.github.io/apidocs/python) 
* Developer wiki pages
    * [[Build system and module structure|Build-the-IAS]]
    * [[Deployment]]
    * [[Configuration database|ConfigurationDatabase]]
    * [[Plugins|Monitored-system-plugins]]: how to feed the IAS with alarms and monitor points
    * [[Covert raw monitor point and values in &brvbar;AS data type|Raw-type-converter]]
    * [[Computing-Element-(ASCE)]]
    * [[Distributed Alarm System Unit|Distributed-Alarm-System-Unit]]
    * [[Supervisor]]
    * [[Validity]]
    * [[IasValueProcessor]]
    * [[Long term database]]
    * [[Self monitoring]]
    * [[Web server sender]]
    * [[Commands]]
* Administration and deployment wiki pages
    * [[Kafka configuration]]
* [&brvbar;AS configuration (CDB+TFs) howto](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Transfer-functions-how-to)
* [[Transfer function in python]]
* [FAQ - troubleshooting](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/FAQ---Frequently-asked-questions-and-troubleshooting)
* [[Hardware requirements]]

------
## Project development and progress

[[IAS git branching]] wiki page describes the actual git branching schema and the purpose of each branch.

### Milestones
* :heavy_check_mark: [Release 13.1.4](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.4.2) - Jun 2025
* :heavy_check_mark: [Release 13.1.3](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.3) - Mar 2025
* :heavy_check_mark: [Release 13.1.2](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.2) - Jan 2025
* :heavy_check_mark: [Release 13.1.1](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.1.1) - Oct 2024
* :heavy_check_mark: [Release 13.1](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/13.1) - Apr 2024
* :heavy_check_mark: [Release 13.0](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v13.0.0) - Dec 2023
* :heavy_check_mark: [Release 12.0](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v12.0) - Oct 2022
* :heavy_check_mark: [Release 11.2](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v11.2) - Oct 2022
* :heavy_check_mark: [Release 11.1](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v11.1) - Apr 2020
* :heavy_check_mark: [Release 11](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v11) - Mar 2020
* :heavy_check_mark: [Release 10.1](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/10.1) - May 2019
* :heavy_check_mark: [[Release 10.x]] - March 2019
* :heavy_check_mark: [[Release 9.x]] - March 2019
* :heavy_check_mark: [[Release 8.x]] - December 2018
* :heavy_check_mark: [[Release 7.x]] - November 2018
* :heavy_check_mark: [[Release 6.x]] - October 2018
* :heavy_check_mark: [[Release 5.x]] - September 2018
* :heavy_check_mark: [[Release 4.x]] - July 2018
* :heavy_check_mark: [[Release 3.x]] - June 2018

### Minutes of meetings
#### 2019
* [Meeting 14 Mar 2019](Meeting-14-Mar-2019)
* [Meeting 05 Feb 2019](Meeting-05-Feb-2019)
* [Meeting 31 Jan 2019](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Meeting-31-Jan-2019---Operators-feedback-report)
* [Meeting 25 Jan 2019](Meeting-25-Jan-2019)
* [Meeting 18 Jan 2019](Meeting-18-Jan-2019)
#### 2018
* [Meeting 28 Nov 2018](Meeting-28-Nov-2018)
* [Meeting 21 Nov 2018](Meeting-21-Nov-2018)
* [Meeting 25 Oct 2018](Meeting-25-Oct-2018)
* [Meeting 17 Oct 2018](Meeting-17-Oct-2018)
* [Meeting 10 Oct 2018](Meeting-10-Oct-2018)
* [Meeting 03 Oct 2018](Meeting-03-Oct-2018)
* [Meeting 28 Aug 2018](Meeting-28-Aug-2018)
* [Meeting 16 Aug 2018](Meeting-16-Aug-2018)
* [Meeting 17 Jul 2018](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Meeting-17-Jul-2018)
* [Meeting 28 Jun 2018](Meeting-28-Jun-2018)
* [Meeting 21 Jun 2018 - ALMA wiki](https://ictwiki.alma.cl/twiki/bin/view/Management/UIRevisionMeeting20180621)
* ~~[Meeting 14 Jun 2018](Meeting-14-Jun-2018)~~
* [Meeting 07 Jun 2018](Meeting-07-Jun-2018)
* [Meeting 29 May 2018](Meeting-29-May-2018)
* [Meeting 24 May 2018](Meeting-24-May-2018)
* [Meeting 17 May 2018](Meeting-17-May-2018)
* [Meeting 10 May 2018](Meeting-10-May-2018)
* [Meeting 04 May 2018](Meeting-04-May-2018)
* [Meeting 25 Apr 2018](Meeting-25-April-2018)
* [Meeting 20 Apr 2018](Meeting-20-April-2018): Presentation to Lidia
* [Meeting 17 Apr 2018](Meeting-17-April-2018)
* [Meeting 10 Apr 2018](Meeting-10-April-2018)
* [Installation of the first version of the IAS at the OSF](Meeting-2018-04-03-(install))
* [Meeting 27 Mar 2018](Meeting-27-March-2018)
* [Meeting 20 Mar 2018](Meeting-20-March-2018)
* [Meeting 15 Mar 2018](Meeting-15-March-2018)
* [Meeting 06 Mar 2018](Meeting-06-March-2018)
* [Meeting 27 Feb 2018](Meeting-27-February-2018)
* [Meeting 20 Feb 2018](Meeting-20-February-2018)
* [Meeting 13 Feb 2018](Meeting-13-February-2018)
* ~~Meeting 05 Feb 2018~~: not held to show the demo
* [Meeting 30 Jan 2018](Meeting-30-January-2018)
* [Meeting 23 Jan 2018](Meeting-23-January-2018)
* [Meeting 18 Jan 2018](Meeting-18-January-2018)
* [Meeting 09 Jan 2018](Meeting-09-January-2018)
* [Videoconf 04 Jan 2018](Videoconf-2018-01-04)
#### 2017
* [Videoconf 20 Dic 2017](Videoconf-2017-12-20)
* [[Videoconf 11 Dec 2017]]
* [[Videoconf 04 Dec 2017]]
* [Videoconf 27 Nov 2017](Videoconf-2017-11-27)
* [Videoconf 20 Nov 2017](Videoconf-2017-11-20)
* [Videoconf 13 Nov 2017](Videoconf-2017-11-13)
* [Videoconf 07 Nov 2017](Videoconf-2017-11-07)
* [[Videocon 17 Oct 2017]]
* [[Videocon 16 Oct 2017]]
* [[Videocon 26 Sep 2017]]
* [[Videocon 21 Sep 2017]]
* [[Videocon 12 Sep 2017]]
* [[Videocon 07 Sep 2017]]

## Duty trips

* [[OSF April 2018]]

------

## Other telecons and events
* [[ALMA-demo-05-Feb-2018]]
* [[Telecon with ASTRI CTA]]