# Participants
* Alessandro Caproni (ESO)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Filippo Fagioli (ASTRI/CTA)

# Topics to discuss
* should we use apach avro in the project, [Issue #78](https://github.com/IntegratedAlarmSystem-Group/ias/issues/78)? Any benifit for you?
  _After discussing the meeting it is clear the communication between the web server and the display would not benefit from avro because. It would be nice to have avro used in the core so we will keep the ticket open to be implemented at low rpiority_
* Is it ok to create v2.0 and install at the AOS? We can go without docker containers if not yet ready. Lat week we agreed to make the release. So unless I hear anything against IO will create the release of the core this week
  _Agreed to make the release with the actual content of the `develop` branch of the core and install at the OSF by means of docker containers. We will provide the same TF we have now and improve later with the algorithm agreed with Emilio_

# Ale´s worklog
* Working on issue [#80](https://github.com/IntegratedAlarmSystem-Group/ias/issues/80) about supporting identical devices (feedback very welcome on the wiki)
* Reviewed requirements and created issues to keep track

# Inria Chile's worklog
* Review of the received KMZ file with information about Alma PADs
* Add new alarm fields received from the core. Issue [#21](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/21). New fields did not affect the functionality of the webserver and now they are available for use.
* Current work on the Issues [#20](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/20) and [#19](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/19).
* Remove dependency on django models for alarm management.

# Filippo´s worklog
* Improve logConf.py and add it into logging folder (branch feature/addLoggingPython-issue#64), i have to do more test before close the ticket.


# Next Steps:

## Inria Chile:
* This week we will work on issues #20 and #19. 
* Adjustment in the display for the first installation in the AOS, among other related tasks.
* Once those issues are done, we can start developing the acknowledge feature.
* We will review the issues in the ias-display repository.

# Next Meeting:
  * Tuesday 27 at 12:00 Chilean time
