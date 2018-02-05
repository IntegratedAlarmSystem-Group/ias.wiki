# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Cristóbal Muñoz (Universidad de Chile, Inria Chile)

# Topics to discuss
* CTA-ESO collaboration published in the CTA news page
* Status of the Demo. I have seen no updates in the [demo wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/ALMA-demo-05-Feb-2018). Are we duplicating the effort? We decided to have the demo running in the ias home with the JSON CDB. You setup is in ias-inria.
   * I propose to run all the tools within a shell so that we can kill them, show what happens, restart and show again what happens. We need the following shells
      * the weather station plugin
      * simulated plugin (to open later)
      * converter
      * Supervisor (with DASU and ASCEs for weather)
      * Supervisor (with DASU and ASCEs for simulated plugin)
   -  R: We already have scripts to run everything remotely using Screen, which allows us to reattach to those processes by name and stop them, making handling easier.
   * What do we need for the web applications?
     R: WebServer: Python3, Python pip, Virtualenv, Redis; Display: NodeJS, Angular CLI, npm. But this installation is already done.
   * The only change I propose to the CDB in ias-inria is to use only 2 supervisors: one for the weather stations and another one for the simulated plugin:

# Ale´s worklog
* Issue #52: still something to be fixed
* Issue #55: implemented and merged in the develop branch

# Inria Chile's worklog (current and last week)
* Improve IAS Display's tabular view
* Update demo to use Supervisor
* Update demo in order to use Screen to run the different components
* Add automatic reconnection to WebServerSender
* Preliminary definition of Alarm's colors and symbols
* First installation of the demo on the final Server

# Filippo´s worklog
* Install and test confluent.

# Tasks for this week
* IAS Core:
  - [ ] There is a typo on the definition of "INITIALIZATION" operational mode (issue [#59](https://github.com/IntegratedAlarmSystem-Group/ias/issues/59))
* Plugins (issue [#1](https://github.com/IntegratedAlarmSystem-Group/ias-plugins/issues/1)):
  - [x] Move Dummy Plugin from integration-tools to plugin repo, with a README
  - [x] Add the rest of the operational modes to the Dummy Plugin
* IAS Display:
  - [x] Replace Alma logo by IAS logo (issue [#7](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/7))
  - [x] Change default "Overview" view (issue [#8](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/8))
  - [ ] Check reconnection issues (issue [#9](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/9))
* IAS WebServer:
  - [ ] Remove old Alarms CDB and refactor of code (issue [#14](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues))
* Demo:
  - [x] Update CDB to use 2 Supervisors: one for the weather plugin and another one for the dummy plugin
  - [x] Create CDB in a new dedicated folder outside of the integration tools
  - [x] Change Converter and Supervisor in order to use iasRun passing the CDB path as argument