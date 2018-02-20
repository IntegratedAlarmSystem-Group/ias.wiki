# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)

# Topics to discuss
* What is the status of [Test the JSON format of the messages sent by the WebServerSender](https://github.com/IntegratedAlarmSystem-Group/ias/issues/51)?
  - Pending, wait until Alessandro, checks changes of new structure of IASValue
* Did you get and try ALMA VPN?
  - Yes but it did not work. If we install the VPN client suggested by Alma (in the email we received) we have problems, the client does not work on our laptops. If we just try to connect using our previous Cisco VPN installation (which works for ESO VPN) it automatically (and without asking permissions) installs the Alma VPN Client. Which, as stated before, does not work.
* Status of issue [#63](https://github.com/IntegratedAlarmSystem-Group/ias/issues/63)
  * It is work on progress together with #31 (we need more timestamps so it makes sense to fix both issues at once); Issue #31 is already fixed in plugin, BasicTypes and the Converter. My hope is to have both tickets fixed by the end of the week
* How should Webserver implement validity calculation according to changes introduced by issue [#63](https://github.com/IntegratedAlarmSystem-Group/ias/issues/63)?
  * Sebastian and I discussed about this at the last meeting. The web server assumes that the value received is actual unless it id not receive the refresh value (refreshValue+delta). This is the global refresh value, not the refresh rate of a `IASValue` that will be removed in the scope of #63. Before the refresh rate expires, the validity received together with the `IASValue`is the validity to use. After the refreshRate+delta such validity must be overridden (`UNRELIABLE`). The algorithm is actually simpler now.
  * Inria will update the explanation of Webserver/Display validity calculation in the Validity wiki page

# Ale´s worklog
* Requested and got a desktop to show the IAS in the OSF control room.
* Working on Issue [#63](https://github.com/IntegratedAlarmSystem-Group/ias/issues/63) and [#31](https://github.com/IntegratedAlarmSystem-Group/ias/issues/31)

# Inria Chile's worklog (current and last week)
- [x] Finished refactor of Ias Webserver, closed issues [#14](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/14) and [#16](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/16)
- [ ] Refactor of IAS Display
- [ ] Improve current table in Display with filters, issue [#10](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/10)
- [x] Updated Validity calculation in Webserver and Display, closed issue [#17](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/17)
- [ ] Update documentation of Webserver and Display

# Filippo´s worklog
* Working on issue [#66](https://github.com/IntegratedAlarmSystem-Group/ias/issues/66) and [#48](https://github.com/IntegratedAlarmSystem-Group/ias/issues/48)

# Next Meeting:
* Tuesday February 27, 15:00

