# Comparison between Django Rest Framework and Pyramid

## Introduction
This wiki presents a brief comparison between Django Rest Framework (DRF) and Pyramid for the development of the IAS Web Server. According to our research both frameworks are good for this purpose. In order to make a comprehensive comparison we identified certain comparison criteria, regarding the requirements for this specific project.

## Preliminary requirements:
We need to be able to:
* Receive alarms from the IAS Core and display them to users in real time
* Acknowledge and shelve alarms
* Manage users and their permissions
* Maintain a modular design, in order to facilitate maintenance
* Ensure the functionality works properly through tests

## Comparison Criteria:
* **Server Sent Events:** in order to notify the GUIs of new alarms, the web server must allow the GUIs to subscribe to it and send them messages in real time. We are considering Server Sent Events for that, and thus, the chosen framework must provide tools to implement this functionality easily.

* **Rest API:** the Web Server must provide a Rest API to allow the GUIs to send actions, such as acknowledgement, shelving, etc.

* **User Management:** we need to be able to create users and assign them different permissions.

* **Modularity:** in order to facilitate replacement of software components, the framework must provide or allow a modular approach.

* **Updated framework and documentation / Community size:** the chosen framework must be documented well enough in order to ensure we will not face "unsolvable" problems later on.

* **Testing tools:** the chosen framework must provide testing tools that allows us to be sure the software is working properly, independently of the IAS Core and the Web GUIs.

## Comparison:
|Criteria|DRF|Pyramid|
|--------|---|-------|
|Server Sent Events| | |
|Rest API| | |
|User Management| | |
|Modularity| | |
|Documentation| | |
|Community| | |
|Testing Tool| | |
