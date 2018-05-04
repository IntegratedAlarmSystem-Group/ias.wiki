# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Filippo Fagioli ([ASTRI/CTA](http://www.brera.inaf.it/astri/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Maximiliano Olivares ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss

* Status of [release 3](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-3.x) but we must absolutely be able to
   * to update the configuration (CDB, filters, TFs)
   * inject monitor point with python [#5](https://github.com/IntegratedAlarmSystem-Group/ias/issues/95)
   * have the main IAS panel (the one with boxes) that is able to open a filtered table

# Ale´s worklog
* Report from the duty trip at the OSF
  * Meeting with Hector (@see [twiki pages](https://ictwiki.alma.cl/twiki/bin/view/Management/IntegratedAlarmSystem)) about Hack, shelve, table...
  * New [IAS area in the ALMA twiki](https://ictwiki.alma.cl/twiki/bin/view/Management/IntegratedAlarmSystem)
    * Created account for Sebastian, Jazmine, Maximiliano and Grazia
  * Defined the schema of DASUs for the alarms for weather conditions (still need reworking)
  * IAS presentation
  * Fixed the problem with Kakfa not deleting logs
  * Big troubles setting the configuration of the IAS with the actual [deployment](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Deployment)
    * Need to change platform from ubuntu to CentOs
  * Working on heartbeat (it is needed to monitor the IAS, one of the requirements)
  * We will be able to deploy out plugins in support server into the APE network
  * found a way to get the association antennas vs pads with a python script (for the weather plugin)
  * found a way to monitor points from utility modules of the antennas with a python script (next set of alarms)
  * found a way to know on which APE networks are the antennas again with a python script
* Started a discussion for handing over the IAS to JAO (now Managers will start discussing who takes what)
  * at a certain point we will have to move (sources to ALMA git bitbucket, JIRA ticketing,...)
* Started to think about a formal acceptance, actually waiting for a reply from Bernard

# Inria Chile's worklog
* Added blinking to distinguish new (unacknowledged) alarms
* Make Webserver create Tickets (object that represents the pending acknowledge of an Alarm) upon Alarm triggering
* Review twiki documents
* Trigger ack modal on Alarm click in the Display
* Analyse Acknowledge options and identify technical difficulties associated to them

# Filippo´s worklog

# Next Meeting:
