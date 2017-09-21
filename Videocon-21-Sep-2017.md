# Videocon 21 Sep 2017

## Participants

- Alessandro Caproni (ESO)
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Sebastián Fehlandt (Inria Chile)

# Topics to discuss

# Summary of discussed topics

## Architecture Proposal

- General comments of the structure presented in the wiki page.
- To consider that:
  - an operator who acknowledge an alarm should add a comment to describe the action to take after the acknowledgement, this action must be stored in a DB,
  - an acknowledged alarm should acknowledge all alarms related through dependencies according to the related hierarchy.
- Three types of communication should be considered: to listen new alarms, to read the CDB to retrieve alarms' information and to write / send operator actions from the GUI.
- Some use cases should be added to the wiki page with the GUI architecture.
- On next merge updates, new classes will be available in the core repository to generate alarms for testing.

# Next Steps

- Next meeting on next Tuesday
- Update GUI Architecture proposal for documentation.
- First development activities. To consider a new repository for the webserver.
- Visit Report to be send on September, 29.

## Other topics

* I saw your installation script. Did I get correctly that you are running/installing on a deb flavor of linux?
   * Current scripts for Ubuntu. To consider final adaptation to official environment with CentOS.