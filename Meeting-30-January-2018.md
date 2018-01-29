# Participants
* Alessandro Caproni (ESO)
* Filippo Fagioli (ASTRI/CTA)
* Sebastián Fehlandt (Inria Chile)
* Jazmine Maldonado (Inria Chile)
* Maximiliano Olivares (Inria Chile)
* Cristóbal Muñoz (Universidad de Chile, Inria Chile)

# Topics to discuss
* CTA-ESO collaboration published in the CTA news page
* Status of the Demo. I have seen no updates in the [demo wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/ALMA-demo-05-Feb-2018). Are we duplicating the effort? We decided to have the demo running in the ias home with the JSON CDB. You setup is in ias-inria.
   * I propose to run all the tools within a shell so that we can kill them, show what happens, restart and show again what happens. We need the following shells
      * the weather station plugin
      * simulated plugin (to open later)
      * converter
      * Supervisor (with DASU and ASCEs for weather)
      * Supervisor (with DASU and ASCEs for simulated plugin)
   * What do we need for the web applications?
   * The only change I propose to the CDB in ias-inria is to use only 2 supervisors: one for the weather stations and another one for the simulated plugin 

# Ale´s worklog
* Issue #52: still something to be fixed
* Issue #55: implemented and merged in the develop branch


# Inria Chile's worklog (current and last week)

# Filippo´s worklog

# Summary:
