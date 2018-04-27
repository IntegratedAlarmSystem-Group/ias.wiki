This release will be installed at the OSF during the duty trip tentatively scheduled for 01/06/2018

# List of improvements

## Core
* Support to replicaton of DASU, ASCEs and plugins
* Heartbeat [#60](https://github.com/IntegratedAlarmSystem-Group/ias/issues/60) to monitor the status of the IAS
* Priority [#82](https://github.com/IntegratedAlarmSystem-Group/ias/issues/82)
* Tentatively: injection of `IASValue`s in the LTDB (Cassandra)

## Web server and display
* Acknowledgement:
  - Database model and implementation in Webserver to handle acknowledgement
  - REST API on Webserver (to provide acknowledgement functionality)
  - Modal component in Display
  - Service in Display to make the requests to Webserver's API
  - Extend acknowledgement to dependent Alarms (based on hierarchy from the IASIOS properties)

* Make Display get data of the CDB from the Webserver:
  - REST API on Webserver (to provide functionality to request data stored on the CDB)
  - Service in Display to make the requests to Webserver's API

* Improvements to the tabular view:
  - Improve explanatory legend
  - Remove timestamp column
  - Add short-description and link to the ALMA wiki page (dummy link for now)
  - Blinking of new Alarms, in order to highlight them and make them easily identifiable
  - :question: Any chance/time to implement [#21](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/21), the ordering of the alarms ?

* Overview panel: in the meantime it will contain only the overview of the Weather Station. That is, a summary of Alarms of Temperature, Humidity and Wind Direction.
  - If I manage to implement [#60](https://github.com/IntegratedAlarmSystem-Group/ias/issues/60), we could have a box for the healthiness of the IAS

## Plugins and transfer functions
* :question: We need a transfer function to summarize alarms from a subsystem. For example: take as input all the weather alarms and generate a global "Weather System" alarm. (Need Ale's help here, if it is not implemented yet, can you help us with that?)
  - there is already the [`MultiplicityTF`](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/CompElement/src/scala/org/eso/ias/asce/transfer/impls/MultiplicityTF.scala) that takes n alarms in inputs and raise the alarm (output) if there are at least x (1<=x<=n) inputs set

## Configuration and Deployment
* Use the new transfer function
* Use the new CDB configuration by templates

## Follow up the milestones:
* Core: [release 3 milestone](https://github.com/IntegratedAlarmSystem-Group/ias/milestone/2)
* Display: [release 3 milestone](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/3)
* Webserver: [release 3 milestone](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/milestone/3)
* Integration Tools: [release 3 milestone](https://github.com/IntegratedAlarmSystem-Group/integration-tools/milestone/1)
