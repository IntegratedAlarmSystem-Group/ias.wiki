This release will be completed **Sept.2018**.

# List of improvements

## Core
* The converters to share the same `group.id` [#112](https://github.com/IntegratedAlarmSystem-Group/ias/issues/112)
* Tentatively: injection of `IASValue`s in the LTDB (Cassandra) [#93](https://github.com/IntegratedAlarmSystem-Group/ias/issues/93)

## Web server and Display
* [x] Pending improvements:
  - [x] Change ack and shelve modals by sidebars
  - [x] Extend ack tree to all subalarms levels, recurisvely
  - [x] New Icons
  - [x] Initialize Alarms (when the webserver starts) based on acknowledgement and shelving states saved in the database
* [x] Weather View
  - [x] Weather Map
  - [x] Weather Sidebar
  - [ ] Weather display configuration, DB models and API
* [x] Array View
  - [x] Array Map
  - [x] Array table
  - [x] Preliminary Array summary (for overview)
  - [ ] Array display configuration, DB models and API


## Plugins and transfer functions


## Configuration and Deployment

## Follow up the milestones:
* Core: [release 5](https://github.com/IntegratedAlarmSystem-Group/ias/milestone/4)
* Display: [release 5 part 1](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/5), [release 5 part 2](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/6), [release 5 part 3](https://github.com/IntegratedAlarmSystem-Group/ias-display/milestone/7)
* Webserver: [release 5](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/milestone/5)
* Integration Tools: 
