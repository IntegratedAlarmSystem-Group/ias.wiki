# Participants
- Alessandro Caproni (ESO)
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Sebastián Fehlandt (Inria Chile)

# Topics to discuss
- Tasks of the past week
  * Get all current alarms
  * Add documentation
  * Proposal to read alarms from the Core
- Preliminary evaluation of options to read alarms from the core
- Questions about the core distribution
- Next steps

# Summary of discussed topics

- Demonstration about the state of the alarms. Comments about the use of a similar logic for ack in the future.
- Comments about the documentation and build options.
- Proposal to read the alarms from the core: 
    1. Http request post (discarded for performance issues)
    2. Read the kafka (or other system) queue from python
    3. Use of a java object from python.
- Observations about the proposal:
    - In favor to replicate the implementation of the java class in python according to the option 2 (python consumer) of the last point. This second option could be useful for other tasks. We can decouple this in 2 modules, the module that reads from the Core could be written in the Core repo, and the module that writes to the Web Server could be written in the Web Server repo.
    - Inria team will add a wiki comparison with the evaluation of these options after having more information. The first option will not be evaluated but is good to write whay it was discarded.
    - To consider the SimpleStringConsumer in the core as a reference.
- About the core distribution: in the first version will be only one queue.
- About the work with Filippo: there is a first plugin that injects data from the CTA weather station (simulated weather station in the meantime).
- DASU development advances.

# Planned week tasks:
- Mention options to get alarms from the Core in the corresponding wiki page : [Options to get Alarms from IAS Core](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/wiki/Options-to-get-Alarms-from-IAS-Core)
- Experiments to compare options 2 and 3 to get Alarms form the Core. Aiming towards the final implementation
 
# Next meeting
Monday 27 of November at 16:00 Germany - 12:00 Chile