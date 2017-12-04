# Participants
- Alessandro Caproni
- Sebastian Fehlandt
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Filippo Fagioli (ASTRI/CTA)

# Topics to discuss


# Ale´s worklog
- DASU implementation finished and merged in the develop branch: tests pass with the exception of one ASCE test that fails updating the validity (@see Issue #19)

# (Ale's ?) Planned week tasks:
- will become more and more busy with the preparation for the temporary transfer, he will get some holidays but has no dates yet
- before leaving he will fix some minor bugs and upgrade the tools used by the IAS (a task left behind for a while to finish the implementation of the DASU)

# Inria Chile´s worklog
- Implementation of Java application that uses the SimpleStringConsumer and sends messages through websockets to the IAS Webserver
- Implementation in progress of a Kafka consumer in Python, replication behaviour of SimpleStringConsumer
- Considerations for comparison of the alternatives

# Inria Chile´s Planned week tasks:
- Finish implementation of the Kafka consumer in Python (see worklog)
- Implementation of some tests for comparison

# Inria Chile's questions:
- What do we need to do to run the whole IAS Core using mock plugins, in order to evaluate "real" load conditions?
- Why is the SimpleStringConsumer not being used in other parts of the IAS Core?
- Can we see Filippo's mock plugin? Can we use it for our tests?
- For the plugins, should we start with the Weather Station? Where can we find references for this? 
 
# Next meeting
Monday 11th of December at 16:00 Germany - 12:00 Chile