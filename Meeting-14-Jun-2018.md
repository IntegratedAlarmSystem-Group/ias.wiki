# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Filippo Fagioli ([ASTRI/CTA](http://www.brera.inaf.it/astri/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Maximiliano Olivares ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss
* Containers
  * How to install python libs? Need to install kafka-python with (`pip install kafka-python`) and maybe `cx_Oracle` to access oracle RDBMS from python.
    * I guess it goes in the core [Dockerfile](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Dockerfile)
  * Comments in line 20 of [Dockerfile](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Dockerfile) says that it is going to build the IAS but it is not the case.
  * the structure of the containers is not what we agreed i.e. services (kafka), IAS core with shared folder, tools (converters, supervisor, plugins)
* Audible for alarms [#106](https://github.com/IntegratedAlarmSystem-Group/ias/issues/106): in spite of my comments in the ticket, IMO the CDB of the IASIO should only associate a sound to a IASIO something like (none, A,B,C,D). Which sounds to play for A, B, C, D is a global configuration of the web server to be passed to the display. Do you agree?
* scala updated to v2.12.6 in the docker container (please ensure nothing is missing)

# Ale´s worklog
* New `Support` module with python scripts to deliver engineering tools (testing, configuring, investigating...) 
* python plugin (in ias-contrib) to get the location of antennas to pads has been developed but cannot send messages to the kafka running in the container

# Inria Chile's worklog

# Filippo´s worklog

# Next Meeting:
