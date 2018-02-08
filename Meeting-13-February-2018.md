# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)

# Topics to discuss
* Identifier of _SINK_ core nodes like the WebServerSender or the Cassandra client
  * IMO they should have a unique Identifier like other core clients but with no parent like the Supervisor
  * should send the heartbeat like other tools will do
* Once we have the heartbeat in place we should probably have a tool that checks the healthiness of the alarm system and provide alarms by means of ASCE/DASU as usual. If something is wrong an alarm should appear in the user panel
* Is it time to start thinking of the final GUI for the user? We should have a kind of checkbox for main subsystems where the user presses to have details
  * one box can be the weather station
  * one box can be the status of the alarm system
  * ACS
  * ...

# Ale´s worklog
* Issue #52: finally fixed
* prepared release 1.0.0 of the core, including API docs

# Inria Chile's worklog (current and last week)

# Filippo´s worklog

# Tasks for this week
