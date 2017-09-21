# GUI Architecure

## Introduction
The GUI must be able to retrieve alarms and monitoring information from the Backstage Database (BSDB) and display them to the users.

### Specific consideration
Specifically, the whole system must be able to perform the following tasks:
1. Receive alarms from the IAS Core and display them to users
2. Allow users to take actions on the alarms, such as:
  - **Acknowledgement:** recognize the alarm and identify a course of action that will lead to its fix
  - **Shelving:** mark the alarm as "seen", in order to avoid confusion uppon the triggering of new alarms. This is not an acknowledgement because the user does not specify a course of action to be taken. In case a user shelves an alarm, the "shelved" state should have a timeout after which the alarms is "unshelved"
3. Make automatic acknowledging (and possibly shelving) of alarms according to their dependencies. This is information is stored in the Configuration Database and should be obtained from there.

## Architecture
The design of this solution is presented considering 3 logical layers:
- **IAS GUI:** a set of Graphical User Interfaces (GUI) whose purpose is display alarms to user and enable them to take specific actions, such as acknowledgement, shelving, etc.

- **IAS WebServer:** a backend to serve the IAS GUI (frontend), whose purpose is to receive alarms from the IAS Core, enrich them with state information, such as acknowledgement state, store them in a Database and send them to IAS GUI.

- **IAS Core:** whose purpose is to get, process and send the alarms from the different subsystems to the IAS WebServer.

This design is summarized in the following diagram:

![Basic Diagram](https://lh4.googleusercontent.com/1s42LhyV8q8XpaGLM5cQkzANMdTIikNXTxkF37sud5TXJTt7WUHD4ja2v26ZuoneqiBy6OevSGuTyts=w1920-h966)

### Web Server (Backend)

### GUI (Frontend)

## Example use cases:

### Alarm Triggering Flow

### Alarm Acknowledging Flow

## Class Diagram

[Class Diagram](https://drive.google.com/open?id=0Bz0Fg8BmY24mYXNkNG9nX2xaVDA)

## Components Diagram

[Component Diagram](https://drive.google.com/open?id=0B7KJMlIvS-KBejNmUGxnbUdqVm8)


### Diagrams (Links to edit)

[Class Diagram](https://drive.google.com/open?id=0B7KJMlIvS-KBT3ZRaG1pamNEMmM)

[Component Diagram](https://drive.google.com/open?id=0Bx4VmHTx71pKMUVhM0RDV2RvWUE)
