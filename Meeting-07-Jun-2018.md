# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Maximiliano Olivares ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss
* deployment of release 3
* tasks for release 4
* :unamused: need to produce 3.0.1 (problems with python logging + new TFs)
* cannot ping the IAS servers from the APE account `iasalarms`: created a ticket but until solved we cannot send alarms from the online software to the IAS. 
  * We found out that the linx box is unresponsive because of disk full

# Ale´s worklog
* Finished the setting of validity constraints in the TF
* Details of the internals of the IASIO (inOut()) are hidden in the TF using encaspluation; this also made the java and scala API more consistent
* release 3 of the core out; API docs updated
* Fixes in python sources
* TF for selecting one valid operational input amongs many is ready

# Inria Chile's worklog
* Complete reimplementation of table view in Display
* Reimplementation of Legend of the table view
* Finished Overview
* Release 3:
  - Webserver,
  - Display
  - Plugins
  - IntegrationTools
* General update of documentation
* Fix tests of Display, still pending testing of part of the new Table (should we deliver this in a Release 3.0.1 -> No)
* Fixed the testing in Jenkins
* Fixed issue of icons not displayed on the production environment
* Start a review of Angular Material for the UI components, in order to migrate from the Nebular framework.

# Filippo´s worklog
* Working on issue [#100](https://github.com/IntegratedAlarmSystem-Group/ias/issues/100)

# Next Meeting:
