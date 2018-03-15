# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Nicolas Singh (Inria Chile)

# Topics to discuss
* From last meeting: Criteria to choose the current state of the weather monitoring points based on examples of responses received from the SOAP request. Conversation about which cases will be evaluated through a Transfer Function (range of values), and which cases will be evaluated in the weather plugin implementation (shutted down or not responding). 
* is it ok for you to install everything one server in the OSF control room or do you prefer to have a deicated virtual machine for the web server?
* ❗️ zookeeper and kafka configuration files have been added to github, in `Tools/config`. We should all use the same configuration.
* Please check if your account on `ias-server01.osf.alma.cl` are ok
* Filippo, I can´t find your plugins in the repo... 
  - Filippo moved them to the develop branch
* when do we produce v2.0.0 and install it on the mountain? Which features to add? I would have the IAS running before the end of the month with only the weather station plugin.
  - We discussed different options and agreed to give it more thought but in the man time we will release version 2.0.0 all together
  - We agreed that whatever numbering schema we use we should maintain master branches compatible among each other all the time.
* Issue [#76](https://github.com/IntegratedAlarmSystem-Group/ias/issues/76). Fixed by Alessandro.
* Docker:
  - We agreed on keep Docker and docker-compose and continue working on Jenkins pipeline with help of Nicolas Singh
  - We agreed on drop screen scripts support in favor of docker. Hence, Inria team will refactor and reorder integration tools repository accordingly
  - We still need to define which registry to use to upload Dcker images. Options discussed:
    - Dockerhub: free for OpenSource projects
    - Create a registry for IAS
    - Inria Chile Registry: no problem for us but maybe it is desirable that the project (IAS) has its own registry
  - Docker compose: It is important to consider:
    1. Shared IAS ROOT value in order to centralize logs, we need to evaluate options, NFS is one of them.
    2. Same jars version on all the ias core components (already solved because the use of the same image to instantiate all the components)
* We shown the Alarm Table view of the IAS Display, the alarm system is not a replica of the current data on the weather station website, so there is no need to include all that information.

# Ale´s worklog
* UTC times [#74](https://github.com/IntegratedAlarmSystem-Group/ias/issues/74)
* Installation of the server in the control room ready: `ias-server01.osf.alma.cl`. Asked 3 additional user accounts for Sebastian, Jazmine and Maximiliano
* Now working on [#53](https://github.com/IntegratedAlarmSystem-Group/ias/issues/53): additional properties for `IASValue`

# Inria Chile's worklog
* Plugins issue [#2](https://github.com/IntegratedAlarmSystem-Group/ias-plugins/issues/2)
* Refactor of IAS Display
* Test alarm table component of IAS Display
* Acknowledgement preliminary proposal

# Filippo´s worklog
* Start working on issue [#64](https://github.com/IntegratedAlarmSystem-Group/ias/issues/64);
* Create a new Branch feature/addLoggingPython-issue#64.

# Next Steps:
- Acknowledgement, shelving and login.
- General an tabular views. Required information about the complementary map for the weather station data.
- When ack, the app should store the timestamp, username and message. More details  (comments) about a reported problem should be included in a related ticket on Jira and should not be part of the application.
- Presentation aspects for the known and ack alarms.
- Production environment on the computer at Alessandro's office
- Review attribute on json message when there is no value. Webserver should be able to deal with missing keys.
- Add slides to the wikipage (deployment proposal)
- Evaluate the use of branches for backward or not guaranteed compatibility advances
- To check the problem with the alma VPN

# Next Meeting:
