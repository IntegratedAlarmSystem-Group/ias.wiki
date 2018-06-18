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
      - Sebastian: Depends on the service that will use kafka-python. If the a converter, supervisor or webserverSender needs it, then it should be in the core image. If not and is, for instance, a plugin, then the plugin image needs to install the libraries.
      - Sebastian: Now, if it is something like the java Plugin library, defined in the core to be used by the plugin implementations, we would need to think a little bit more about it. Probably replicate the scheme of an artifactory. I suggest we set a work meeting to work in this kind of things together.
  * Comments in line 20 of [Dockerfile](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Dockerfile) says that it is going to build the IAS but it is not the case.
    - Sebastian: It is the case, we are not commenting line by line, just the main points. Anyway, feel free to modify the comments if this bothers you.
  * the structure of the containers is not what we agreed i.e. services (kafka), IAS core with shared folder, tools (converters, supervisor, plugins)
     - Sebastian: Core images do share the base image. As we have said before, since the containers are using the same image they are actually sharing the image, it is not a copy for each of them. Hence, they share everything they need to read (jars, config files, etc) through the image. The files they need to write, which now are just the logs, are being shared in a volume mounted on the host machine (the logs folder alongside the docker-compose files).
     - Sebastian: I do not understand what is wrong about kafka.
* Audible for alarms [#106](https://github.com/IntegratedAlarmSystem-Group/ias/issues/106): in spite of my comments in the ticket, IMO the CDB of the IASIO should only associate a sound to a IASIO something like (none, A,B,C,D). Which sounds to play for A, B, C, D is a global configuration of the web server to be passed to the display. Do you agree?
  - Sebastian: That sounds good. This way we separate concerns. Cdb defines which IASIOS shoudl have the same sound, but each actual sound is another configuration.
* scala updated to v2.12.6 in the docker container (please ensure nothing is missing)

# Ale´s worklog
* New `Support` module with python scripts to deliver engineering tools (testing, configuring, investigating...) 
* python plugin (in ias-contrib) to get the location of antennas to pads has been developed but cannot send messages to the kafka running in the container

# Inria Chile's worklog
* Display:
  - Upgraded to Angular 6 [#40](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/40)
  - Made display request Alarm documentation URLs to the Webserver (CDB) [#43](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/43)
  - Findings regarding dependencies [#28](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/28)
  - Working on removing Nebular: [#41](https://github.com/IntegratedAlarmSystem-Group/ias-display/issues/41)
* Webserver:
  - Added doc_url field to the Iasio model and allow CDB-API to provide it [#32](https://github.com/IntegratedAlarmSystem-Group/ias-webserver/issues/32)
* Plugins:
  - Fix excessive logging of AlmaWeatherPlugin: [#4](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/issues/4)
  - Refactor of AlmaWeatherPlugin
  - Replicate scheme of properties of the Core in the Plugins in order to pass some parameters [#5](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/issues/5)
* Integration Tools:
  - Allowed external processes to access kafka from the containers [#9](https://github.com/IntegratedAlarmSystem-Group/integration-tools/issues/9) (working in a firewall-free tcp6-friendly environment, to be closed when it is working on the ias-server)

# Filippo´s worklog
* Continue working on issue [#100](https://github.com/IntegratedAlarmSystem-Group/ias/issues/100)

# Next Meeting:
