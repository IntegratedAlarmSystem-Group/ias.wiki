# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Filippo Fagioli ([ASTRI/CTA](http://www.brera.inaf.it/astri/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss
* I would like to have a jenkins installation that tests the entire IAS as I now have only a setup for the core. Can INRIA provide a virtual machine with their setup?
  - We decided to install a Jenkins in Alessandro's server (or VM Ware) and Inria will replicate the Jenkins jobs there, pushing the docker images to Dockerhub. Then we will remove Inria Jenkins jobs. (Low Priority)

* docker registry@INRIA: we cannot make ALMA dependent of INRIA as it must work even if the network from San Pedro to here does not work. We shall then provide a registry for ALMA/ESO. Can we duplicate the INRIA one in a vmware at the mountain?
  - We have Jenkins, the docker the registry and the Maven artifactory running in Linode machines through docker, we do not use vmware virtual machines but we use docker. What we could do is replicate this with docker and provide Jenkins, registry and artifactory services for the project. Our idea is to make Jenkins run tests upon each commit to the develop or master branches and trigger the creation of docker images if the tests pass. We can ask our sys-admin for help with this. When would you like to do this change? We understand it is needed in the end but can we continue using Inria services for a while or do we need to change it sooner for some reason?
  - We decided, that in the meantime we will move to Dockerhub. Later on, we can replicate the Jenkins, Artifactory, Registry installation at Alma.

* Did you try the virtual machine with oracle? Is that ok or do you need something else?
  - Not yet, we have been working on fixing the logging issues and continue configuring Jenkins to finish the pipeline. When this is done we can replicate in Alma as discussed above

* Do we really need the time column? It is not clear to me what the table shows because the time changes even if the alarm does not. I guess it is the last update time. IMO we should not display the time because if the vaue is actual is visible from the validity. On the other hand it is a important info for us (developers)> I think we already talk to have this table with 2 modalities: standard and administrator (i.e. developers)
  - Actually, can we have 2 very simple views of this table: one shows only the alarms with their names (i.e. the left-most column) and another one that shows all the columns; they would be the standard (operator) and detailed (engineer) view of the table of alarms
  - Sebastian: We should decide what is best for the end users with them. Until we have an instance for that, we can just keep this view as is and continue working on the rest. We can still register all these observations, but any final decision should be based on UX work.
  - Ale: the table should show the short description of alarms
  - We decided:
    - To remove the timestamp as is misleading.
    - Later on, think about 2 (or 3) different versions of this view, in terms of amount of data (columns) to show in order to satisfy different user needs.

* From Sebastian email: we should decide how to setup the logger for plugins:
  - In the time being we can remove the logs made by the Plugins and keep only the logs created by Docker (which are taken from standard output). We should add logrotate.

# Ale´s worklog
* Fixing in the logs
* working on the replication of the DASUs: [#85](https://github.com/IntegratedAlarmSystem-Group/ias/issues/80)

# Inria Chile's worklog
* Fixing the logs
* Configuration of Jenkins to push plugins JARs to artifactory
* Change Kafka configuration in docker-composes (zookeeper config is missing)

# Filippo´s worklog

# Next Steps:
* Inria Team:
  - Change zookeeper config in docker
  - Remove timestamp from display
  - Test Alma VPN

## Inria Chile:
# Other topics

# Next Meeting:
* Tuesday April 17, 12:00 (Chile) 15:00 (UTC)