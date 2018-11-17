This wiki page contains FAQ and trouble shooting hints collected while delivering the IAS to ALMA.
Please, if have any questions let us know and we will add it and reply to this wiki.


***
#  Where are the log files saved?
Logs are written in the console and in text file. The location is defined by the `$IAS_LOGS_FOLDER` environment variable (set by default in `$IAS_ROOT/logs`).

* Where is the log configuration?
IAS uses logback for the logging. The configuration file is in `Utils/config/ logback.xml` and installed in `$AIS_ROOT/config`.
Kafka uses log4j and for that reason IAS kafka connectors like the LTDB feeder uses log4j. 
The configuration file is `SinkClient/config/kafka-connect-log4j.xml`.

# How to change the log level of IAS tools?
IAS tools get the log level from the CDB, the command line or the default (from logback.xml) if not available.

For example the Supervisor takes the log in this order:
1 from the command line (`-x` or `--logLevel` parameter), if defined
1 from the supervisor configuration in the CDB, if defined
1 from the IAS configuration in the CDB, if defined,
1 from logback configuration file if none of the others was found

# Can we check what is published in the kafka topics?
At the present the IAS uses 3 topics: plugin, core and heartbeat. 
The values published in the three topics are non compressed, human readable json string.
Kafka provides tools for dumping the content what is published in a topic but the IAS provide a useful shortcut:
```iasDumpKafkaTopic -t topicName```
A nice colored pretty printing of the json strings is given by `jq` (you might need to install this package):
```iasDumpKafkaTopic -t topicName|jq```

    * Debugging tools that can be used to provide insight into the tool. For example, provide basic example to query the Apache Kafka queue, or to increase log level in transfer function.
There is no way to query a queue because it is not a RDB. The only way to know what is in a kafka queue is to dump its dynamic content for example with iasDumpKafkaTopic. 
Increase the log level is done by changing the CDB and restarting the component.

    * FAQ
No problem to write a FAQ but I have no hints of which questions to answer there. I will be happy to add the reply to any of your questions. Should I convert this reply into a FAQ?

* Examples of the points above can be seen in https://ictwiki.alma.cl/twiki/bin/view/SoftOps/StandaloneWeatherStation, and https://ictwiki.alma.cl/twiki/bin/view/SoftOps/MonitoringDevices.
* What should we monitor to know that the IAS is in good shape (Queue lenght, CPU usage, memory, etc)
The IAS will monitor itself (the last feature I have to implement after the LTDB) and display alarms if something is not working.
Disk space used by kafka should remain constant because data older tan one hour are automatically deleted by the framework. In the past month we noticed that an increase of disk usage might be due to kafka misconfiguration.
If the components are too slow getting data from the queues than kafka will not remove the data and the disk space increases. To debug this case you should check the statistics written in the logs. 
The ASCE monitors the execution of the TF: if it throws an exception or its execution time is too high the TF will not be executed anymore. Both cases are clearly logged and the alarm displayed in the panel will be marked as invalid.

* What are alarms conditions of the system itself, that we can identify and act upon them.
Alarms will be displayed in the browser. Alarms should never be invalid in the panel. If an alarm is invalid it could mean that
•	The TF that produces it has been inhibited (too slow or throwing exception)
•	Supervisor/DASU/ASCE not running
•	Plugin or converter not working (it the IASIO is produced by a plugin)
•	External causes like network down
If all the alarms are invalid in the browser than it could be that kafka is down (no disk space left for example), the web server sender is not running, no network connection.
Single point of failure like the webserver sender and the converter can be replicated.

* Backups: In case of a catastrofic loss, indicate which files and/or databases should we backup.
Not sure I understood this question…
The way the IAS has been designed require only to restart the crashed components to have the alarms in the panel after few moments. This is because each alarm and monitor point is sent on change and periodically.
In case of server loss, I would backup the logs. CDB backups should be provided by the VCS.

* How to run the IAS in a simulated environment. This will be used for developing new configurations/plugins before they hit production.
We are deploying with docker containers (see ias-contrib repo), so you could use dockers to deploy in your simulated environment. There are two plugins that simulate the generation of monitor points, the DummyPlugin and the MultiDummyPlugin.
You can also run the IAS in virtual machines (on top of dockers if you like) to duplicate the production environment. Production plugin could send monitor points to the simulated environment by passing the kafka server of the simulated system instead of the one of the production.
If you want to check what a plugin produces using a simulated environment you must pass to the plugin the kafka server of the simulated environment and check what the plugin pushes in the plugin kafka topic for example.
If you change the CDB configuration run the iasCdbChecker  to check the correctness of the change. 
If you want to check a new TF you can write test that do not require the entire IAS loop (there are many example in the TransferFunctions module). If you change the deployment in the CDB you can start the supervisors in the simulated environment and let plugins push IASIOs in the kafka server of the simulated environment.
There are many use cases for testing. Using wvirtual machines with or without dockers for the deployments could help.

* Ports used in plugins, DASU, IAS Core, Web Service, for IT/Networking purposes. Also please indicate if the communication is TCP or UDP.
IAS tools do not communicate directly but through the BSDB kafka. The ports are 9092 for kafka and 2181 for zookeeper.
External tools need to be able to send data to kafka, including plugins so port 9092 and 2091 must accept incoming connections.
Python plugins communicate to the java counter part via UDP (the port is part of the configuration). Usually python plugins run in the same server of their java counterpart: it is the java part that connects to kafka.
The WebServerSender sends alarms to the web server with websockets port 8000. The URI (customizable with a java property) is ws://localhost:8000/core/ by default (i.e it assumes that the server runs in the same host of the web server sender).
Other tools might access different ports but these are mostly outcoming connections like the SMTP port of the email sender or the port of the LTDB feeder.
Up to know we did not ask IT of any special setup in the IAS servers.
On the format, we have agreed that a .md file is good enough. If you could deliver them in a /doc directory it would be great.
Ok, that can be done.
