# Minutes

## Location

Skype telecon.

## Participants

* Alessandro Caproni (ESO)
* Joseph Schwartz (ASTRI/CTA)
* Gino Tosti (ASTRI/CTA)

## Minutes

Gino has been put in charge of safety and alarm system for the Cerenkov Telescope Array and wanted to understand what is the Integrated alarm system and evaluate if such alarm system can be used in [CTA](https://www.cta-observatory.org/) and, if it is the case, explore a possible collaboration.

Alessandro explained the core concept of the IAS with the separation of plugins and the core. Plugins independently collect monitor point values and alarms sent to the core for processing.
The user interfaces, developed mostly by INRIA, will show the alarms to the operators that musst take an counter action.

The alarm system does not take any action. It presents alarms and allow the operators to easily retrieve information on the action to fix a problem. 

CTA uses mostly OPCUA standard. 
In that case they could reuse the plugin by writing a layer of software to get monitor point values from OPCUA. 
The plugin takes care of collecting and sending values to the core of the alarm system.
It is clear that this solution does not work for all the real cases. 
For example accessing data from a database is likely to happen.

Alessandro reported the status of the integrated alarm system as of 19/09/2017: infrastructure and testing with jenkins ready, plugins ready, converter almost complete, ASCEs developed in scala.
Transfer functions can be written in java and scala. Other systems under investigation like for example python or LUA. Possibly avoid ti write a DSL.
Alessandro deadline is to test a first version in the OSF in january when he will move to Chile to better follow up the project.

Gino will talk about the IAS at the next CTA management meeting and explore if a collaboration is possible.

Alessandro stated that at this early stage of the project there is room for changes to adapt also CTA specific needs. This would be more difficult in future when the IAS will be in use.
Collaboration can happen in several areas and both sides could benefit for example having more features implemented.

Gino mentioned that one of his employee could be assigned to spend some time in the development of the IAS.

Alessandro stated that the ACS alarm system proved not to be effective mostly because:
* it runs together with a ACS session so it will not display alarms when ACS is down
* reduction rules proven not to be satisfactory
* this alarm system is not used in ALMA control room so we do not expect big improvements
It is possible to edit the code to fix some of those problems but it should probably be done entirely by CTA.
However, the ACS responsible in JAO should be asked about that.

A discussion about the future of the alarm systems in ALMA will happen at the next ICT leads meeting, mid october.

Alessandro will pass by Milan 27/09. and proposed to organize a short meeting to explain details of the IAS and limits of the ACS alarm system. 
All agreed to try to meet if it is possible.