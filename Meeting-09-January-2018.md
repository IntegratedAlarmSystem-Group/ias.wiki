# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Cristóbal Muñoz (Universidad de Chile, Inria Chile)

# Topics to discuss
* *IAS demo is scheduled for 05/Feb*
* Priorities from [Issue #4](https://github.com/IntegratedAlarmSystem-Group/ias/issues/4): I propose 4 priorities, apart of the active/inactive state of the alarm. Is that ok?
  - A priori yes, but we should validate this with Emilio and other end-users (if it is not already validated with them)
* web application should access the IAS CDB to get alarm configurations. Is there any plan/idea about that?
  - Yes, we added the CDB as an external database to the WebServer. We can connect directly if you provide us credentials to access with reading permissions.
* Is there something else that Cristobal would like to do in the mean time?
  - In the meantime, Cristóbal will help Inria to integrate everything for the demo.
* Questions about the IAS demo on 05/Feb:
  - Who is going to the demo?
  - Is it only for ESO or also Inria?
  - Should Inria Team be there?
  - Where will it be?
* What do we need for the demo?
* Some questions about the DASUs configuration
* Next meetings and vacations

# Ale´s worklog
* Asked Emilio about next plugin as I would like to implement in the IAS one of the scripts implemented by operators. A reply expected early this week. Is there something else that Cristobal would like to do in the mean time?
* Use of pyhton 3.x got the green light
* Talk with Jose about replacing oracle with a open source RDB. No spacial preferences between postgres and mysql. Let´s see what he says
* Meeting with Tzu
  * vmware for the IAS at the OSF
  * a tester to collaborate with us (delayed to when a version of the IAS is running at the OSF)
  * IAS deplyment and release cycle: Tzu would like to join it to the ALMA online life cycle at least for testing; the IAS is independent of ALMA so we would like to have IAS releases independent as well during the development
  * Tzu confirmed that we can use ALMA Cassandra server to save IAS data (this is whatever goes in the BSDB, essentially `IASValue`)
* Created a wiki page for deviation on the requirements
* ESO/CTA collaboration news will be out soon as they final final text has been produced
* Emilio gave us the python source codes of the operator alarm panels. Could the next plugin be one of them?

# Inria worklog (current and last week)
* Incorporation of CDB to Webserver
* Finish WebServerSender test
* Add validity to Webserver and Display
* Revision of DASU and Converters configuration

# Filippo´s worklog