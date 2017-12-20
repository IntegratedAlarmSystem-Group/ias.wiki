# Participants
- Alessandro Caproni
- Sebastian Fehlandt (Inria Chile)
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Cristóbal Muñoz (Inria Chile)
- Filippo Fagioli (ASTRI/CTA)

# Topics to discuss

# Ale´s worklog

# Ale's Planned week tasks:

# Inria Chile´s worklog
* Finished encapsulation of Core's Java Sender to Web Server (WebServerSender)
* Refactor and filtering of WebServer's CoreConsumer
* Reviewed documentation of weather station subsystems
* Reviewed plugins documentation and executed PluginExample

# Inria Chile´s Planned week tasks:
* Display: GUIs content revision with Emilio Barrios
* Webserver: 
  - Review CDB and identify which data would be needed by the WebServer
  - Model and include that data in the WebServer (not reading directly from the CDB, that will be pending)
* Plugins:
  - Get data from Weather Systems
  - Start weather station plugin

# Questions

# Summary of discussed topics

- Presentation of Cristobal Muñoz. Work on plugins - Inria Chile Internship.
- About the plugins, it will be considered another repository for the plugins. The weather stations seems to be and independent component.
- Utils functions should be part of the core in the plugin module.
- Comments about the current review of the required data from the CDB.
  - Questions about the state of a node, with childs with alarms.
    - To consider a priority on the outputs of the DASUs more than other values.
    - Alarms should be configurated to see child alarms from parents.
- Presentation of current demo of generated messages sent to kafka, consumed by the webserver and displayed on the basic GUI.
    - Observations about the states of alarms after stop receiving related messages.
    - Validity aspects should be considered in the future.
- VPN problems on mac. Installer for this kind of OS seems to be corrupted.
    - Should be possible to download another installer from Cisco.
- ALMA Common Software plugins could be an option after the development of the Weather Station Plugin.
- Weather Station data could be considered for a next demo.
- To consider if during the development of the Weather Station plugins could be collected information about the issue #32 in the ias repository.


# Next meeting
Beginning of January, 2018