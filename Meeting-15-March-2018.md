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
* when do we produce v2.0.0 and install it on the mountain? Which features to add? I would have the IAS running before the end of the month with only the weather station plugin.
* Issue [#76](https://github.com/IntegratedAlarmSystem-Group/ias/issues/76)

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

# Next Meeting:
