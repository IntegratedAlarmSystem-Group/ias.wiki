# Purpose

The validity is an attribute of a monitor point or alarm to estimate its reliability and allows operators and engineers to easily understand if they can trust the information provided by the IAS. 
In the GUIs, a dedicated color coding will be used to show the validity.

At the present a value can only be either ```Reliable``` or ```Unreliable```. The latter represents the case when a value has not been produced in time: operators cannot trust if what they see still represents the actual situation in the monitored system.

# Validity of ```IASValue```s produced by plugins 

The validity can be set as unreliable by a plugin if a fresh value is not provided in time by the monitored system.
The value provided buy a monitored system travels through the network to be stored in a temporary kafka queue (T): it is processed by the Converter and stored as * ```IASValue```in the IO queue to be processed by the DASUs.

Even if the monitored system produced the fresh value in time, its validity can be changed because of
* network problem sending the value to the T queue
* the Converter was too slow to translate the value in the proper ```IASValue``` representation (this step includes getting the value from the T queue and pushing it back in the IO queue i.e. any slowness introduced by the message passing framework, kafka)

Adding timestamps for each steps allows to identify the bottleneck

# Validity of ```IASValue```s produced by DASUs

The DASU gets ```IASValue```s from the IO queues and produce a new ```IASValue``` delegating by a set of ASCEs.

The validity of the ```IASValue``` produced by the DASU depends by the validity of its inputs: if all the inputs are valid then th e alarm (or synthetic parameter) produced by the DASU is valid otherwise it is marked as invalid bvfore being pushed in the IO queue.
