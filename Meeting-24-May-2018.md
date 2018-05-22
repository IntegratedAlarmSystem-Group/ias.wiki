# Participants
* Alessandro Caproni ([ESO](http://www.eso.org/public/))
* Filippo Fagioli ([ASTRI/CTA](http://www.brera.inaf.it/astri/))
* Jazmine Maldonado ([Inria Chile](http://inria.cl/))
* Maximiliano Olivares ([Inria Chile](http://inria.cl/))
* Sebastian Fehlandt ([Inria Chile](http://inria.cl/))

# Topics to discuss
* Progress of [release 3](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Release-3.x)
* Weather plugin
  * `logback.xml` included in the plugin
  * how does it take IAS jars? there are also some that are very old like `org/eso/ias/prototype/input/`
  * external jars: how to keep in sync with those in the core?
  * what are there properties in the [config.json](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/blob/develop/Plugins/AlmaWeatherStationPlugin/config.json)?
    The constructor of [Plugin](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/plugin/src/java/org/eso/ias/plugin/Plugin.java) automatically adds the monitor points taken from the config file. Why does the [WeatherPlugin](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/blob/develop/Plugins/AlmaWeatherStationPlugin/src/WeatherPlugin.java) adds new monitor points (lines 75-77)? 
* What is the status of the testing? I prepared the virtual machine with oracle long ago. I would integrate the testing of the webserver and the display into the existing IAS jenkins

# Ale´s worklog
  * Alarm priorities implemented [#82](https://github.com/IntegratedAlarmSystem-Group/ias/issues/82)
  * Looking at Cassandra; it is installed in `pc017982`.
  * The kafka server is in the CDB (java property overrides the value [#99](https://github.com/IntegratedAlarmSystem-Group/ias/issues/99)
  * New [diagram](https://ictwiki.alma.cl/twiki/bin/view/Management/WeatherStationAlarms#Reviewed_configuration_with_PMs) for weather alarms

# Inria Chile's worklog

# Filippo´s worklog

# Next Meeting:
