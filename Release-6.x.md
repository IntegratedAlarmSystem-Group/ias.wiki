This release will be completed **24 Oct. 2018**.

# List of improvements

## Core
* Improvements in the templates [#124](https://github.com/IntegratedAlarmSystem-Group/ias/issues/124)
* Validity of alarms change too often [#131](https://github.com/IntegratedAlarmSystem-Group/ias/issues/131)
* The IAS to monitor itself [#126](https://github.com/IntegratedAlarmSystem-Group/ias/issues/126)
* Missing operational mode for malfunctioning devices [#121](https://github.com/IntegratedAlarmSystem-Group/ias/issues/121)
* The kafka consumer of the DASU must collect and send more IASValues in a single message to the listener [#39](https://github.com/IntegratedAlarmSystem-Group/ias/issues/39)
* Add custom filters to the KafkaCoreConsumer  [#133](https://github.com/IntegratedAlarmSystem-Group/ias/issues/133)
* Tentatively
  * injection of `IASValue`s in the LTDB (Cassandra) [#93](https://github.com/IntegratedAlarmSystem-Group/ias/issues/93)
  * Kafka producers to use only one client.id between several producers [#110](https://github.com/IntegratedAlarmSystem-Group/ias/issues/110)
  * Ensure the topolgy of the IAS is a-cyclic  (cdb checker) [#70](https://github.com/IntegratedAlarmSystem-Group/ias/issues/70)

## Webserver:
* Support OperationalMode MALFUNCTIONING: [#48](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/48)
* Support relation between antennas and pads [#46](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/46)
* Replace sqlite CDB by json CDB: [#45](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/45)
* Clean Core ID for templated alarms: [#50](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/50)
* Initialize Alarms based on Panels AlarmConfix and Iasios that are output of Supervisors: [#51](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/51)[#52](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/52)
* Support sound property of IASIOS [#53](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/53)
* Forbid Shelving alarms if their iasios have canShelve set to false [#54](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/54)

## Display:
* Support OperationalMode MALFUNCTIONING: [#73](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/73)
* Add markers for the AOS to the maps [#82](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/82)
* Reorganization of antennas sidebar [#81](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/81)
* Refactorization to manage the ack and shelve routing actions in the routing service [#80](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/80)
* Fix navigation issues between Shelve/Unshelve of the same alarm: [#70](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/70)
* Highlight errors in Ack and Shelve requests [#71](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/71)
* Show only non-acknowledged alarms in Ack Tree [#77](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/77)
* Use app theme to define markers colors in maps [#79](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/79)
* Make Alarm Component support text and/or icons [#78](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/78)
* Show shelving time and timeout of a shelved alarm [#76](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/76)
* Update bootstrap to fix security vulnerability [#72](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/72)
* Get antennas-pads relation from webserver [#68](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/68)
* Display nearby antennas instead of nearby pads in Weather view [#69](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/69)
* Trigger sounds on alarms arrival [#18](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/18)
* Reevaluated (unchanged) badges colors [#83](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/83)
* Add filter toggles to the Table [#11](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/11)
* Fix table sorting issues [#76](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/76)
* Forbid Shelving alarms if their iasios have canShelve set to false [#88](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/88)

## Plugins and transfer functions

## Configuration and Deployment

## Follow up the milestones:
* Core: [release 6](https://github.com/IntegratedAlarmSystem-Group/ias/milestone/5)
* Display: [release 6](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/9)
* Webserver: [release 6](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/milestone/7)
* Integration Tools: 
