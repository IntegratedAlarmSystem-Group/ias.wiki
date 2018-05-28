A proper configuration allows the IAs produce the alarms.
The configuration does not need changes in the core but might trigger changes in the panels.

The configuration is done by setting the the CDB and developing transfer functions.

# CDB configuration

CDB configuration allows to associate inputs to ACSEs, ASCEs to DASUs, DASUs to supervisors and transfer functions to ASCE.

## ASCE 

The configuration of the ASCEs includes
* the list of inputs expected by the ASCE
* the output of the ASCE
* the transfer function to apply to the inputs

Often the list of inputs must match with the inputs required by the transfer function. 
In case of mismatch the TF throws an exception at build time, initialization or run-time. 
In any case the core does not run again a TF that failed at a certain point in time.

The transfer function to run is composed of the java/scala class name plus the implementation language.
The implementation language is needed by the ASCE to handled pass the data structure in the proper format. 
The most performant programming language is scala that use the same data structures of the core that is written in scala.

The configuration of the ASCE accepts a user defined list of properties that will be accessible to the ASCE itself (@see the [ASCE wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Computing-Element-%28ASCE%29)) and to the transfer function.
Setting java property is the way to reuse general purpose TF like the MinMaxThreashod that set alarms whenever the value in input is lower than the min threshold or greater than the max threshold: the min and max thresholds are passedd by setting the `org.eso.ias.tf.minmaxthreshold.lowOn` and `org.eso.ias.tf.minmaxthreshold.lowOff` java properties.

## DASU

The configuration of the DASU assigns ASCEs to DASUs.

The DASU builds the connection between ASCEs, the topology of the DASU, from the inputs and outputs of each ASCEs.
The DASU ensures that there are no cycles in the connections.

## Supervisor

The configuration of the Supervisor assigns DASUs to it.

DASUs are not directly connected: the output of each DASU goes straight to the BSDB.
If one DASU running in one supervisor needs the output produced by another DASU it will get it from the BSDB even if the two DASUs run in the same supervisor.

# Transfer functions

The transfer functions contains the heuristic needed by the ASCE to produce the output depending on the value of the inputs.
The output of an ASCE is normally an alarm that can be clear or set with a given priority.
There are cases where the output of a ASCE is a synthetic parameter of any supported IAS data type. 
Such synthetic parameters are stored in the BSDB as the alarms are can be the inputs of DASUs and ASCEs.

The purpose of synthetic parameters is to produce value to be reused by many other ASCEs reducing replication.
They can also be used to decompose a complex heuristic in sub task allowing to write shorter and clearer TFs.

The powerful of the IAS is mostly given by the fact that it is possible to write and run whatever TF to cope even with the most complex cases.


## TF APIs

The TF API is composed of three methods that needs to be implemented:
* `initialize`: the ASCE runs this method soon after builnding the TF; all the initialization should go in this method
* `shutdown`: is the method called by the ASCE before shutting down to the the TF release all the allocated resource
* `eval`: invoked by the ASCE when a new set of inputs must be processed to produce the output

`eval` contains the heuristic to evaluate the inputs and produce the output and as such is the most important method.
It receives as parameters a map of the inputs and the last computed output.

The map of inputs contains all the inputs needed by the TF: if the ASCE does not have all the inputs (not yet published in the BSDB for example) then it does not invoke `eval()`.
Once all the inputs have been received by the ASCE then it executes `eval()` even if only one of the inputs change but passing all the inputs.
At a given point in time the map of inputs passed to `eval()`could contain very old inputs whose value is therefore invalid.

Note that even if the inputs did not change, the ASCE runs `eval()` at regular time intervals to assess the validity of the output (see [validity wiki](https://github.com/IntegratedAlarmSystem-Group/ias/wiki/Validity)).


## TF guiledlines
stetefull
Reuse the same output
short and fast
DASU to modelling complex devices
replication