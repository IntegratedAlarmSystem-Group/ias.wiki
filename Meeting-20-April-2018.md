# Participants
* Alessandro Caproni (ESO)
* Lidia Dominguez (ESO)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)

# Topics to discuss
* Ale´s [duty trip to the OSF](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/OSF-April-2018) most likely begin next thursday and lasts one week.
* Grazia, Jasmine, Sebastian, Maximiliano and Ale, to go at the OSF around the end of May beginning of June. Would those dates fit with INRIA schedule?
  - We need to confirm with Grazia next week but it seems to be OK. 
  * We will [release v3](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-3.x) in that days. We have to write what we want to deliver in that release.
* Discussion with ALMA management yesterday about the handover, possible extension of INRIA contract.
  - :grinning: 
* From now one: open issues instead (or aside) of actions in the wiki of the weekly meetings
* Did any of you told me that the delayed alarm transfer function does not work?
  - Jazmine: I tried to change the tf in the CDB and it didn't work, but we didn't explore the issue in depth. Maybe we can solve it together.
* Is anything missing or incomplete in the core that blocks the development of the web server and the panels?
  - We need to adapt the webserver (and the demo CDB) to the changes in the core, besides that we don't see anything yet.
* Implementation of ACK/Shelve: can initially be done in a table without hierarchy? then improved later with dependencies? [#14](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/14) + [#15](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/15)
  - Yes, that is actually what we are doing.
* Status of documentation. Are web server and display up-to-date? Last update reported in the weekly meeting on 27/02. 
  - The documentation of the webserver and the display is updated in github when we release to master branch. Hence, currently it is up to date with the last release.
  - We have tried to maintain documented the changes we have been doing in the develop branches, but we will give it a thorough revision before we make the next release.
* New version of kafka with docker? [#2](https://github.com/IntegratedAlarmSystem-Group/integration-tools/issues/2)
  - We agreed it is low priority, so we will give it a try when we finish the acknowledge.
* Topological map of weather station
  - We recently received the sources from Emmanuel. It will be reviewed to implement the related component.
* ALMA VPN
  - We tried with the Cisco AnyConnect according to the ALMA instructions. It did not work in Ubuntu.
  - We tried with the ESO Cisco AnyConnect using the ALMA credentials and it did not work neither.
  - Sebastian sent an email yesterday and we do not have an answer yet.

## Left off from weekly meeting actions
* 13/02: Rename ias-plugins repo to ias-contrib
* 13/02 [preset of filters in the table[(https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/11)
* 13/02: [Display with overview/chessboard](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/16)
* 13/02: Login + authentication - [#13](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/13)
* 15/03: Review attribute on json message when there is no value. Webserver should be able to deal with missing keys.
* 15/03: Add slides to the wikipage (deployment proposal)
  - Done, added to the [IAS website](https://integratedalarmsystem-group.github.io/)
* 27/03: Modify the CDB docker file to expose the files and allow us to modify the CDB
* 10/04: change configuration of zookeeper

## Review of tickets
### ias-display
* Can we close [Add preliminary color coding](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/5)?
* About [Reconnection of Display to WebServer is not working properly on every browser](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/9): note that firefox is the official browser that we are supposed to support
* [Top level view](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/16)
* [Audibles](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/18)