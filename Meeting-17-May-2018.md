# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Filippo Fagioli ([ASTRI/CTA](http://www.brera.inaf.it/astri/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Maximiliano Olivares ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss
* Duty trip at the OSF postponed due to new contract negotiation
* Progress of [release 3](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-3.x)
  * Display provides acknowledge functionality of a Alarm on click, but the selection of dependencies to acknowledge is pending
  * Webserver provides acknowledge functionality of multiple alarms at once, but the auto acknowledgement of dependencies is pending
  * Currently, when an Alarm changes from SET to CLEAR with no acknowledgement, the Alarm is auto acknowledged. We can change this behaviour after Release 3, depending on feedback and priorities.
    * The alarm must be acknowledged anyhow to avoid that a problem passed without being noticed by an operator. If we want auto-ACK, it should set for specific alarms in the CDB.
      * We agree on leave this at this state for Release 3, and improve for the next one.
      * We will define an intermediate state between "Unacknowledged Alarms", between "New Alarms" and "Acknowledged Alarms", and confirm and get feedback from Emilio on how to show this. Also for Release 4
  * Nicolas have been working on changing docker images to CentOS.
* I have found an interesting [article about Java and Docker containers](http://royvanrijn.com/blog/2018/05/java-and-docker-memory-limits/)
  * We will check with Nicolas Singh
* Change structure and name of ias-plugins: can we do this, does anyone have anything pending to merge?
* Meeting with CTA yesterday. We discussed potential use of [drools](https://docs.jboss.org/drools/release/7.7.0.Final/drools-docs/html_single/index.html) together with the IAS

# Ale´s worklog
* Development of the python plugin complete [#95](https://github.com/IntegratedAlarmSystem-Group/ias/issues/95)
* Upgrade of core tools: scala-test, scala-logging- scalactic, junit5
* kafka 1.1 installed in IAS server (where applicable)
* Implementing the priority levels [#82](https://github.com/IntegratedAlarmSystem-Group/ias/issues/82)

# Inria Chile's worklog
* Fix VPN access issues
* Finish basic acknowledge in display:
  * Closed issue [#14](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/14)
  * Split one of the requirements of the issue to: [#30](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/30)
  * Closed issue [#25](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/25)
* Finish basic acknowledge in webserver:
  * Closed issue [#23](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/23)
  * Closed issue [#26](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/26)
  * Closed issue [#27](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/27)
  * Closed issue [#28](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/28)

# Filippo´s worklog
* Working on issue [#102](https://github.com/IntegratedAlarmSystem-Group/ias/issues/102)

# Next Meeting:
* Thursday 24 May, 12:00 pm (Chile)