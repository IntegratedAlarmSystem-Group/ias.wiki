# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)

# Topics to discuss
* Criteria to choose the current state of the weather monitoring points based on examples of responses received from the SOAP request. Conversation about which cases will be evaluated through a Transfer Function (range of values), and which cases will be evaluated in the weather plugin implementation (shutted down or not responding). 
* Consistent release numbering schema across multiple repositories. Please read my proposal in the [git branching wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/IAS-git-branching). Sebastian and myself already discussed this topic at the latest face to face meeting at Inria so this should just be a formalization of an agreed approach
* :exclamation: please avoid using `iasRun`to start Supervisors and Converters but use `iasSupervisor`and `iasConverter`.
* Discuss communication of changes in the a component which may impact others.
  - Write a comment in the issue before closing if any of the changes associated to it imply a backwards incompatibility. 
  - Add a JSON or CDB entry example in the comment.
  - Tag the issue with label "compatibility-change".

# Ale´s worklog
* Log file names improved with the ID of the core tool [#72](https://github.com/IntegratedAlarmSystem-Group/ias/issues/72)
* Added a property to define kafka servers list [#68](https://github.com/IntegratedAlarmSystem-Group/ias/issues/68)
* Sending of IASValues at regular time interval implemented [#63](https://github.com/IntegratedAlarmSystem-Group/ias/issues/63)
* Sending of full running IDs of dependent monitor points implemented [#65](https://github.com/IntegratedAlarmSystem-Group/ias/issues/65)


# Inria Chile's worklog
## Last week:
- [x] Fix small bug in IAS Display
- [x] Update documentation of Webserver and Display (new releases)

## This week:
- [x] Refactor of the webserver according to the changes in the Ias Core (fields and format of the IasValue) 
- [ ] Still refactoring IAS Display
- [ ] Improve configuration of AlmaWeatherPlugin and DummyPlugin. Issue [#2](https://github.com/IntegratedAlarmSystem-Group/ias-plugins/issues/2)
- [ ] Discuss options for acknowledge implementation

# Filippo´s worklog
* Create a new Branch (feature/GlobalFilter-issue#48) and upload IAS with improve plugin;

# Next Meeting:
March 15 10:00, Inria Chile office.
