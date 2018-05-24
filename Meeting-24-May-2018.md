# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Filippo Fagioli ([ASTRI/CTA](http://www.brera.inaf.it/astri/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Maximiliano Olivares ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss
* Progress of [release 3](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-3.x)
* Weather plugin
  * `logback.xml` included in the plugin
  * how does it take IAS jars? there are also some that are very old like `org/eso/ias/prototype/input/`
    - IAS Jars are pushed to the artifactory after every push to develop and master branches, JARs are tagged with "prod" (for master) and "dev" (for develop). The plugins are built by gradle pulling the appropriate JARs from the artifactory. With this approach the JARs should always be consistent
  * external jars: how to keep in sync with those in the core?
    - Both, the Core and the Plugins should pull external JARs form the same artifactory/Maven repo and the same versions. This way they will be consistent.
  * what are there properties in the [config.json](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/blob/develop/Plugins/AlmaWeatherStationPlugin/config.json)?
    - We already discussed this, it is map to associate the name of the monitoring point in the IAS and the number and parameter to extract from the SOAP request.
    The constructor of [Plugin](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/plugin/src/java/org/eso/ias/plugin/Plugin.java) automatically adds the monitor points taken from the config file.
  * Why does the [WeatherPlugin](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/blob/develop/Plugins/AlmaWeatherStationPlugin/src/WeatherPlugin.java) adds new monitor points (lines 75-77)?
    - It does not add new monitor points, that variable "monitorPoints" is just a HashMap to handle the properties (discussed in the last point). The definition of monitor points of the AlmaWeatherPlugin is still being done by the Plugin class.
* What is the status of the testing? I prepared the virtual machine with oracle long ago. I would integrate the testing of the webserver and the display into the existing IAS jenkins
  - Unit testing in each repo.
  - Executed automatically by Jenkins (Inria Jenkins) after every push to develop and master branches (everything except Core).
  - We have not checked the Virtual machine.
  - Sebastian (personal opinion): I agree that we should integrate this in the Alma Jenkins. I propose we start replacing Jenkins jobs in GUI configuration by scripts as a low priority task (with help of Nicolás), and then, once finished, proceed to change to the Alma Jenkins
* Compatibility issues:
  - Do we need to add a flag (Heartbeat frequency) when we run the components now? The Converter fails because it expects a non-zero HB frequency
    * Ale: HB is a global property defined in the IAS table or JSON. The CDB in the Supervisor module offers a valid example. It has an entry like `"hbFrequency":"5"`. I have added this entry in the develop branch.
  - It seems we need to update the CDB for the Supervisors. We already renamed "dasusIDs" to "dasusToDeploy" but we still have problems
    * Ale: The new format for DASUs supports templates, each entry must be like `{"dasuId":"Dasu1","templateId":null,"instance":null}`. I already updated the CDB in the develop branch
  - There is a problem of thread handling in the new implementation of the WebserverSender
  - These issues can be seen executing the following:
```
cd integration-tools/docker/production
docker-compose -f docker-compose-dev.yml up -d
docker-compose -f docker-compose-dev.yml logs converter
docker-compose -f docker-compose-dev.yml logs supervisor
docker-compose -f docker-compose-dev.yml logs sender
```

# Ale´s worklog
  * Alarm priorities implemented [#82](https://github.com/IntegratedAlarmSystem-Group/ias/issues/82)
  * Looking at Cassandra; it is installed in `pc017982`.
  * The kafka server is in the CDB (java property overrides the value [#99](https://github.com/IntegratedAlarmSystem-Group/ias/issues/99)
  * New [diagram](https://ictwiki.alma.cl/twiki/bin/view/Management/WeatherStationAlarms#Reviewed_configuration_with_PMs) for weather alarms
  * Asked IT to create a new account in the APEs to deploy python scripts and java plugin for the IAS

# Inria Chile's worklog
  * Implemented recursive upwards acknowledgement: [#29](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/29)
  * Finished change of docker images to CentOS
  * Made Jenkins push ias jars to artifactory when building the IAS Core image.
  * Moved Kafka image to a repo in the [alarmsystem](https://hub.docker.com/r/alarmsystem/) organization on DockerHub
  * Moving other images to the [alarmsystem](https://hub.docker.com/r/alarmsystem/) organization on DockerHub, in progress
  * Improving the look and feel of Acknowledge modal on display
  * Improved the Table view on Display: https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/24
  * Adding new timestamp as requested by Hector

# Filippo´s worklog
* End issue [#102](https://github.com/IntegratedAlarmSystem-Group/ias/issues/102) wait for the ok for close the ticket.
* Start working on issue [#100] (https://github.com/IntegratedAlarmSystem-Group/ias/issues/100)
# Next Meeting:
