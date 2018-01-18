# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Cristóbal Muñoz (Universidad de Chile, Inria Chile)

# Topics to discuss
* Status of the Demo. I would make the release when the development of the Supervisor will be finished. Is that Ok?
* Did you loo at the sources generating alarms for the weather in control room? TIt is different then just getting values from Tzu´s weather station.

# Ale´s worklog
* Development of Supervisor finished: implementing a test then I will merge to the develop branch. I would include it in the release for the demo.
* Priority: Emilio, Bernard and myself agreed to have 4 priorities in the core to be mapped in 2 levels the display. The mapping in the display must be customizable in case need more levels in the panels in future.
   * Is there a config file for the web-server/display?

# Inria Chile's worklog (current and last week)
* Improve validity in Webserver, to identify when messages are not coming from a monitoring point and change its validity accordingly
* Replaced SimpleStringConsumer by KafkaIasiosConsumer in the WebServerSender
* Implementation of script to build CDB JSONs for the demo
* Make weather plugin not update values if they are too old
* Basic configuration of Plugins, DASUs and Converters for the demo
* Update WebServer according to changes in the IAS Core: make CoreConsumer get ID from the fullRunningID

# Filippo´s worklog
* Test the DASU element, now the DASU can read from the converter kafka topic and write alarm if there are.

