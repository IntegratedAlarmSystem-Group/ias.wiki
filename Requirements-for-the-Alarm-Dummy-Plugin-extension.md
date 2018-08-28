**Current State:**

Currently the alarm dummy plugin publishes ias-values of type INT associated to one monitoring point in the kafka queue. On start, it publishes ias-values with value 10, operational mode "operational" and refresh time of 1000 milliseconds. We can modify the value, operational mode or refresh time through command line. The id of the monitoring point can be specified in the third argument (optional) and by default the id is "dummy". 

The MultiDummyPlugin will be developed in the repository [https://github.com/IntegratedAlarmSystem-Group/ias-contrib](https://github.com/IntegratedAlarmSystem-Group/ias-contrib) in a folder "Plugins/MultiDummyPlugin".

The code related with the MultiDummyPlugin must be developed in a branch created specifically to this extension.
Any other modification to other plugins must be developed in a new branch.

**Requirements:**

- Modify the alarm dummy plugin to publish ias-values associated with several monitoring points. 
- The names/ids of the monitoring points will be defined in a file and the plugin must read it on start. 
- The plugin must publish default values for each monitoring point. 
- The user can update the value, operational mode or refresh time of an specific monitoring point through command line specifying the monitoring point name/id.

**References:**
- [Dummy Plugin Repository](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/tree/develop/Plugins/DummyPlugin)
- [Introduction to Git Version Control](http://rogerdudler.github.io/git-guide/)
- [Introduction to Git Flow](https://danielkummer.github.io/git-flow-cheatsheet/): We use this tool to make the use of git easier and avoid errors.

