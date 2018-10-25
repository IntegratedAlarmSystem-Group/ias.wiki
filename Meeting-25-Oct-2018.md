# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Arturo Hoffstadt ([ALMA](http://www.alma.cl)
* Grazia Prato ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))

# Topics to discuss
* Status of [release 6](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-6.x)
  - Webserver ready
  - Display:
    - Working on sorting and filtering of the table
    - Starting the new Overview
* Did you have time to check the getting of alarms for the power with `modubus`?
  - No
* Reaction time from JAO seems to be very slow: no reply to emails, no code merged in the alma repo, no progress with Jenkins... This could easily become an issue later.
  - I do not agree with this assesment, and I will do appreciate that you bring this kind of complains to me first. -- ArturoHoffstadt
* Meeting between myself, Emilio and Bernard this morning to double check the requirements before going officially to the acceptance.
* OSF duty trip: Sebastian and Jazmine 9-13/11; Ale 9-18/11; weather, ACS and online alarms takes priority; after that stability and performances; training to operators and developers

# Ale´s worklog
* Started the implementation of the [LTDB](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Long-term-database). Disk space requirements estimated as well. Will install the server in ias-server02
* Handover documentation.
* Taking utility module monitor points from redis does not seem too complicated but I suspect that the system at the OSF is not working. 
* Able to get values from the dashboard. But how reliable is that?
* LTDB: defined tables for IASIOs in Cassandra; writing a kafka connector. Writing in the LTDB i spending still

# Inria Chile's worklog
* Added sounds [#18](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/18)
* Working on table filters [#11](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/11)
* Working on table sorting [#58](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/58)
* Presentation for event in Valdivia (this is reusable work for documentation/presentations later)


# Next Meeting:
