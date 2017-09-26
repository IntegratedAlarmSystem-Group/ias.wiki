# Videocon 26 Sep 2017

## Participants

- Alessandro Caproni (ESO)
- Maximiliano Olivares (Inria Chile)
- Jazmine Maldonado (Inria Chile)
- Sebastián Fehlandt (Inria Chile)

# Topics to discuss

* Any further issue with your VPN accounts?
* I would like to put one/two pictures of the mockup interfaces prepared by INRIA diuring the IAS workshop. Is that ok? I will credit INRIA Chile for that of course (I mean for the workshop and the pictures).

I have seen that Jazmine created 2 new repositories for the web server and the display as we agreed last week.

* We need to explicitly mention LGPL. IAS standard modules includes LGPL doc.
* I would like to have modules for each functionality and not a big application for example according to your architecture schema, it would be one component for the `AlarmReceiver`, one for the `ConfigRetriever`, one for the `LogSender` and so on. I know that we are talking about functionalities more then modules sometimes.
   * provide a high level build script that goes through all the modules for the complete build (see ias repository for that)
* About technology: we should discuss what to use case by case and be uniform all along the project. For example I am using `ant`as a build system but I seem to understand that you are going for `maven`.
* Modules must have the IAS module structure described in [Build with ant](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Build-with-ant): create modules with `iasCreateModule`

For the full build we need to build code from the 3 repos

1. ias
1. web server
1. display

Does it make sense to write a script that does all the magic? I ma not totally sure because of deployment.

The deployment can be in different servers but we have dependencies so IMO we should have all the sources built in IAS_ROOT as the core is currently doing. But we need to include IAS core jars in tomcat (at least those to get alarms). How are you going to do that?