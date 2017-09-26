# Videocon 26 Sep 2017

## Participants

- Alessandro Caproni (ESO)
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Sebastián Fehlandt (Inria Chile)

# Topics to discuss

* I have seen that Jazmine created 2 new repositories for the web server and the display as we agreed last week.
  * We need to explicitly mention LGPL. I am including GLPL doc in each module.
  * I would like to have modules for each functionality and not a big application for example according to your architecture schema, it would be one component for the `AlarmReceiver`, one for the `ConfigRetriever`, one for the `LogSender` and so on. I know that we are talking about functionalities more then modules sometimes.
  * About technology: we should discuss what to use case by case and be uniform all along the project. For example I am using `ant`as a build system but I seem to understand that you are going for `maven`.
   * Modules must have the IAS module structure described in [Build with ant](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Build-with-ant)