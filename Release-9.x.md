This release will be completed **7 Mar. 2019**.

# List of improvements

## Core
* [Monitoring tool](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Self-monitoring)
* Refactoring of the identifer used by heartbeats that is separated from the Identifier used by core components like the IASIOs, ASCEs, DASUs, Spervisors..
* Improvements in the transfer functions

## Web applications
* Improvements in Antennas display:
  - Change bars for boxes in main antennas sidebar
  - Improve colors of boxes for colorblind staff
  - Add tags or lines to show alarm priority and help distinguish set alarms for unknown and maintenance operational modes
  - Add table for antennas sub alarms
* Improve Table performance
* General package update and fix vulnerabilities
* Show alarm's props:
  - In hover over alarm icons
  - In table
  - In ack/shelve panels
* Fix issue with alarms sounds
* Fix incorrect redirection of Wiki button when URL starts with https
* Improve loading and reloading of ack and shelve panels
* Protect Webserver from anonymous connection to CoreConsumer

## Plugins and transfer functions

## Configuration and Deployment
* Update the configuration of Antenna Alarms
* Add monitor points for IAS Monitoring
* Add IAS Monitor service to docker-compose files
* Add password for authentication of WebserverSender in Webserver
* Define the Django SECRET_KEY from environment variables to improve security

## Follow up the milestones:
* Core: [release 9](https://github.com/IntegratedAlarmSystem-Group/ias/milestone/8)
* Display: [release 9](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/12)
* Webserver: [release 9](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/milestone/10)
* Integration Tools: 
