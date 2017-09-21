# GUI Architecure

## Introduction

The IAS Web Server must be able to read alarms and monitoring information from the Backstage Database and makes them available to the GUI. As a first approach it is considered the use of Angular 4 for the GUI, a webserver under the use of the Spring Framework, using Apache Tomcat.

Provided a producer mechanism for the alarms, the system will receive the alarms from the core through an Alarm Receiver component. Then, the alarms will be send to a general observable class (IAS Manager) which will manage the actions over the alarms and enriched them with relevant states (acknowledge, shelved, among others). The acknowledge state would be stored in a database. For now, shelve commands are considered as local actions and are not shown in this document.

The IAS Manager will notify two observers, the GUI Observer Controller will send updates to the GUIs, and the Database Observer will update the database. The GUI Observer Controller will send messages using Server-Sent Events (SSE) regarding its advantages for push messages, which could be enough compared to WebSockets, which are also an alternative to be evaluated, according to the project requirements.

The push mechanism for the alarms could be replaced by an API REST.

## Class Diagram

[Class Diagram](https://drive.google.com/open?id=0Bz0Fg8BmY24mYXNkNG9nX2xaVDA)

## Components Diagram

[Component Diagram](https://drive.google.com/open?id=0B7KJMlIvS-KBejNmUGxnbUdqVm8)


### Diagrams (Links to edit)

[Class Diagram](https://drive.google.com/open?id=0B7KJMlIvS-KBT3ZRaG1pamNEMmM)

[Component Diagram](https://drive.google.com/open?id=0Bx4VmHTx71pKMUVhM0RDV2RvWUE)



