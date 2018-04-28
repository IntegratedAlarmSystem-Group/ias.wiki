I wanted to configure the IAS by adding better WS alarms as described here in [WeatherStationAlarms](https://ictwiki.alma.cl/twiki/bin/view/Management/WeatherStationAlarms)

For that I would need to change the CDB and this is feasible as it is in our repo. My understanding is that I could change the Cdb in `/usr/src/cdb`. Then restart the supervisor container to see the effect of the changes.
The disadvantage is that I will have to copy the changes in our repo. An alternaive is to change the CDB in the repo and restart the entire IAS. This could be a bit slower.

What if I have to add new TFs? The TFs we have right now are in the core so I should write a new TF in the master branch of the core that is not what we want exactly.
The life cycle of CDB, TFs and plugins must not follow the life cycle of the core. This is the reason to have plugin and TF in a dedicated repo. While this is true for the plugins, it is not for TFs. Filters for plugin shall also go in that repo. TFs and filters are loaded at run-time with reflection so the build succeeds even if TFs and filters are built later.

Without docker containers this is very easy to achieve as all the executables go in the `$IAS_ROOT` and the `iasRun` does all the magic building the classpath for java and scala and so on.
So without dockers, I can build a new TF and install in `$IAS_ROOT` and restart the supervisor. It does not matter from where I build the TF.

`iasRun` builds the classpath by looking for jars in `../lib` and then in `$IAS_ROOT/lib`. This means that if I am developing the supervisor in `Supervisor/src`, after building I can run my version of the Supervisor because the jar goes in `Supervisor/lib`. When finished `ant/install` pushes the jar in `$IAS_ROOT/lib` that is the integration area.

It is clear that docker container is not intended for development but IMO our configuration of container does not fit in operation either because we should be able to quickly update the CDB, modify and add new TFs, plugins and filters.
Changes in the core, web server and display follow another life cycle: a fix in the core must be backported in the master branch to be available in operations. New features will be implemented in the develop branch.

Another problem we have is about logging. All the logs. All the logs should go in `$IAS_ROOT/log` to ease debugging. Checking problems in operations means to change container if we need to correlate the logs of various tools.

Finally, the CDB installed in operations should be checked out of the repository sothat we can change the CDB and commit changes in the repo.

The only solution I see in the short term is to deploy in operation without docker containers until we find a solution to the problem. This means
* install kafka in /opt (this will not change often)
* build the core (creates the IAS_ROOT)
* install the CDB
* run the tools with a bash/python script

We shall then refactor our docker containers. Tis is my proposal
1. kafka serrvice stays untouched (but with a newer version of kafka)
1. one containers builds and install `$IAS_ROOT` from the master branch
1. one container installs the CDB
1. start one container for each tool:
   * using the root installed by the other container
   * using the CDB installed by the other container
   * logging in the root