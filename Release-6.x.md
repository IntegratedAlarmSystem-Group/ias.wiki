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

## Webserver and Display
* Table performance improvements
* Update overview according to last mockups
* Replace sqlite CDb by json CDB
* Initialize Alarms based on AlarmConfig and CDB IASIOS
* Support relation between antennas and pads

## Webserver:
* 



## Plugins and transfer functions

## Configuration and Deployment

## Follow up the milestones:
* Core: [release 6](https://github.com/IntegratedAlarmSystem-Group/ias/milestone/5)
* Display: [release 6](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/9)
* Webserver: [release 6](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/milestone/7)
* Integration Tools: 
