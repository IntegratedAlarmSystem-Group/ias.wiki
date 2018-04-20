# Participants
* Alessandro Caproni (ESO)
* Lidia Dominguez (ESO)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)

# Topics to discuss
* Ale´s [duty trip to the OSF](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/OSF-April-2018) most likely begin next thursday and lasts one week.
* Grazia, Jasmine, Sebastian, Maximiliano and Ale, to go at the OSF around the end of May beginning of June. Would those dates fit with INRIA schedule?
  * We will [release v3](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-3.x) in that days. We have to write what we want to deliver in that release 
* Discussion with ALMA management yesterday about the handover, possible extension of INRIA contract.
* From now one: open issues instead (or aside) of actions in the wiki of the weekly meetings
* Did any of you told me that the delayed alarm transfer function does not work?
* Is anything missing or incomplete in the core that blocks the development of the web server and the panels?
* Implementation of ACK/Shelve: can initially be done in a table without hierarchy? then improved later with dependencies? [#14](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/14) + [#15](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/15)
* Status of documentation. Are web server and display up-to-date? Last update reported in the weekly meeting on 27/02. 
* New version of kafka with docker? [#2](https://github.com/IntegratedAlarmSystem-Group/integration-tools/issues/2)
* Topological map of weather station
* ALMA VPN

## Left off from weekly meeting actions
* 13/02: Rename ias-plugins repo to ias-contrib
* 13/02 [preset of filters in the table[(https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/11)
* 13/02: [Display with overview/chessboard](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/16)
* 13/02: Login + authentication - [#13](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/13)
* 15/03: Review attribute on json message when there is no value. Webserver should be able to deal with missing keys.
* 15/03: Add slides to the wikipage (deployment proposal)
* 27/03: Modify the CDB docker file to expose the files and allow us to modify the CDB
* 10/04: change configuration of zookeeper

## Review of tickets
### ias-display
* Can we close [Add preliminary color coding](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/5)?
* About [Reconnection of Display to WebServer is not working properly on every browser](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/9): note that firefox is the official browser that we are supposed to support
* [Top level view](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/16)
* [Audibles](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/18)