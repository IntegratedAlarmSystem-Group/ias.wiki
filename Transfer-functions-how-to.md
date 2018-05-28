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