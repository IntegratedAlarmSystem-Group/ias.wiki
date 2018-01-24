# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Cristóbal Muñoz (Universidad de Chile, Inria Chile)

# Topics to discuss
* Status of the Demo.

# Ale´s worklog
* Issue #52.

# Inria Chile's worklog (current and last week)
* Installation of repos in Server for demo
* Update weather plugin
* Update the demo to use the Supervisor
* Improvement of table view of the IAS Display 

# Filippo´s worklog
* Test the supervisor and DASU;
* Cassandra overview for storage IASValue.

# Summary:
* Required for the demo: Kill the plugin and restart the plugin or the webserver
* Webserversender should be able to reconnect, to it in both Java and bash. (Created IAS Core's issue [#56](https://github.com/IntegratedAlarmSystem-Group/ias/issues/56))
* Color patterns should be able to show clear/set, valid/invalid and operational state. It is required to see a set alarm, even if it is invalid (Updated IAS Display's issue [#5](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/5))
* General comments about the cdb:
  - Consider to add the cdb for the demo in the integration space
  - Integration space and cdb for the demo could be useful for integration tests
  - Consider to allow a CDB path as argument (Created issue [#57](https://github.com/IntegratedAlarmSystem-Group/ias/issues/57))
* Apparently there is an issue with plugins validity, once they are set as invalid they do not recover even if the messages are received in time again. To be further reviewed, issue will be created accordingly.
* Pending update for the issue about timestamp. Validation could be avoid in the meantime if the issue can not be solved by the time of the demo.
