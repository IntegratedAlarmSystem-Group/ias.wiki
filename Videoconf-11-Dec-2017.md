# Participants
- Alessandro Caproni
- Sebastian Fehlandt
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Filippo Fagioli (ASTRI/CTA)

# Topics to discuss

# Ale´s worklog
* Ugraded kafka to v1.0 and zookeeper to v3.4.11
* Prepared (pre)release [0.3.0](https://github.com/IntegratedAlarmSystem-Group/ias/releases/tag/v0.3.0)
* API docs re-generated
* Fixed issue #19 i.e. adding the [[Validity]] to the ```IASValue``` (backported in develop and master)

# Ale's Planned week tasks:
* Preparation for TT in Chile

# Inria Chile´s worklog
- Made Web Server's CoreConsumer create, update or filter alarms according to messages from the Core
- Created Kafka producer of mock Alarms (strings) in the Core (CoreKafkaProducer)
- Prepared next UX Activities
- Pending encapsulation of Core's Java Sender to Web Server

# Inria Chile´s Planned week tasks:
- Finish encapsulation of Core's Java Sender to Web Server
- Review documentation of weather station subsystems
- Review plugins code and documentation
- First steps in plugins development

# Questions
* How is the testing of web server and web applications?
  * R: In the IAS Web Server we use the Django testing suite. Everything has been developed with Test Driven Development
  * R: In the IAS Display we use Jasmine for unit test of components and services. The AlarmService is tested, the component has only the basic tests since it is a very basic component with data binding and no logic.

# Summary of discussed topics

# Next meeting
Wednesday 20 of December at 16:00 Germany - 12:00 Chile