**Current State:**

Currently the alarm dummy plugin publishes ias-values of type INT associated to one monitoring point in the kafka queue. On start, it publishes ias-values with value 0, operational mode "operational" and refresh time of 1000 milliseconds. We can modify the value, operational mode or refresh time through command line. The id of the monitoring point can be specified in the third argument (optional) and by default the id is "dummy". 

The MultiDummyPlugin will be developed in the repository [https://github.com/IntegratedAlarmSystem-Group/ias-contrib](https://github.com/IntegratedAlarmSystem-Group/ias-contrib) in a folder "Plugins/MultiDummyPlugin".

The code related with the MultiDummyPlugin must be developed in a branch created specifically to this extension.
Any other modification to other plugins must be developed in a new branch.

**Requirements:**
- Modify the alarm dummy plugin to publish ias-values associated with several monitoring points. 
- The plugin must publish default values for each monitoring point, on startup. 
- The user must be able to interact with the interface as it works now, that is, without needing to specify the ID. For this, a new instruction must be added to change the current selected ID.
- The names/ids of the monitoring points must be defined in a file that the plugin will read on start.

**Examples of instructions for the interactive command line:**
```
current
current id: dummy-2

value 10
dummy-2 value updated to 10.0

id dummy32
id changed to dummy32

value 13
dummy-32 value updated to 13.0
```

**Optional Requirements:**
- The user should be able to update the value, operational mode or refresh time of a specific monitoring point through the command line specifying the monitoring point name/id

**Examples of instructions for the interactive command line:**
```
id dummy1 value 10
dummy1 value updated to 10.0

id dummy32 mode maintenance
dummy32 mode updated to maintenance
```

**References:**
- [Dummy Plugin Repository](https://github.com/IntegratedAlarmSystem-Group/ias-contrib/tree/develop/Plugins/DummyPlugin)
- [Introduction to Git Version Control](http://rogerdudler.github.io/git-guide/)
- [Introduction to Git Flow](https://danielkummer.github.io/git-flow-cheatsheet/): We use this tool to make the use of git easier and avoid errors.

