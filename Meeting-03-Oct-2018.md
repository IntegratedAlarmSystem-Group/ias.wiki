# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Arturo Hoffstadt ([ALMA](http://www.alma.cl)
* Grazia Prato ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))

# Topics to discuss
* Changes in the log level: it is selected by setting the log in the IAS (logback remains as fallback). Override by setting the log in CDB of the tool like the Supervisor or in the command line with `-x`
* Investigation of the flashing of values at the OSF. Now the site is up and still flashing. Need some tool to investigate; the only relevant finding is that the Antennas Supervisor instantiated more than *800* threads. No clue why yet
* Separation of CDB into a separate repo

# Ale´s worklog
* Assignement of log levels by tools
* Improvements in the statistics published by DASUs and Supervisor #129
* Removed a deprecated Kafka poll #128
* Investigation of the flashing at the OSF
* Prepared the document for the handover iterating with Erich.
* Discussed with JAO about the repository in ALMA bitbucket. Hope to have a reply by the end of this week and clone the repos there by the end of next week.

# Inria Chile's worklog
* Added new tools to Jenkins pipelines
* Refactoring docker-compose files for development [#16](https://github.com/IntegratedAlarmSystem-Group/integration-tools/issues/16)
* Modifying Sender to accept filters and pass them to the KafkaPublisher [#17](https://github.com/IntegratedAlarmSystem-Group/integration-tools/issues/17)

# Next Meeting:
