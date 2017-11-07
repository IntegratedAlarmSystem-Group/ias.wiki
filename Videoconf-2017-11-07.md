# Participants
- Alessandro Caproni (ESO)
- Maximiliano Olivares (Inria Chile)
- Sebastián Fehlandt (Inria Chile)

# Planned Week Tasks
- Finish Alarm Consumers
- Finish Communication of changes to listening clients in progress
- Create basic client in Angular 2

# Outcome of the week:
- Alarm Consumers finished
- Communication with IAS display working
- Basic client in Angular 2 working

# Others
- Move pages related to the Web Server from this wiki to the wiki of the Web Server Repository

# Topics to discuss
- Which License should we use, GLP3 or LGPL3?
- Should we change the license files according to previous question?
- Next Steps

# Summary of discussed topics
- Advances on the feature to receive message from webserver on the display application
- Demonstration about current advances. Messages on display after creation, update or delete operations on mock alarms.
- Definition of WebServer as buffer of Alarms from the Core. The Web Server must only send updates to Display GUIs when a new alarm is triggered or a previous alarm state is changed.
- Web Server database is for temporary purposes only (for now at least)
- Agreements:
  * Rely on Core validity for now, later on we can check validity regarding when the GUI receives an alarm.
  * Focus on reception of alarms for now.
  * Acknowledgement and other operations will be implemented later
  * Brief discussion about login strategy.
  * Add documentation to corresponding wiki pages
- Next steps:
  * Basic modifications on the wiki
  * Add Operational Mode and colors for SET and CLEARED to the basic Display component (based on issue about color coding in the Core repository)
  * Make Web Server read definition of Alarms from the Config DB
  * Open issue and create wiki page with proposals to get alarms from the Core to the Web Server

# After the meeting:
- Confirmation about the use of LGPL3 license.

# Next meeting:
Monday 13 of November at 16:00 Germany - 12:00 Chile