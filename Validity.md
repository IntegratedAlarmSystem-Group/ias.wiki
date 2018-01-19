# Purpose

The validity is an attribute of a monitor point or alarm to estimate its reliability and allows operators and engineers to easily understand if they can trust the information provided by the IAS. 
In the GUIs, a dedicated color coding will be used to show the validity.

At the present a value can only be either ```Reliable``` or ```Unreliable```. The latter represents the case when a value has not been produced in time: operators cannot trust if what they see still represents the actual situation in the monitored system.

# Validity of a `IASValue` produced by plugins 

The validity must be set as unreliable by a plugin if a fresh value is not provided in time by the monitored system.
The value provided buy a monitored system travels through the network to be stored in a temporary kafka queue (T): it is processed by the Converter and stored as * `IASValue` in the IO queue to be processed by the DASUs.

Even if the monitored system produced the fresh value in time, its validity must be re-evaluated when processing because of
* network problem sending the value to the T queue
* the Converter was too slow to translate the value in the proper `IASValue` representation (this step includes getting the value from the T queue and pushing it back in the IO queue i.e. any slowness introduced by the message passing framework, kafka)

Adding timestamps for each steps allows to identify the bottleneck.

# Validity of a ```IASValue``` produced by DASUs

The DASU gets ```IASValue```s from the IO queues and produce a new ```IASValue``` delegating by a set of ASCEs.

The validity of the ```IASValue``` produced by the DASU depends by the validity of its inputs: if all the inputs are valid then th e alarm (or synthetic parameter) produced by the DASU is valid otherwise it is marked as invalid before being pushed in the IO queue.

# Validity update heuristic
* the plugin sets the validity of each value before pushing to the T queue: unreliable if the monitored system did not provide the value in time; reliable otherwise; the plugin 
  * set the time when the value has been provided by the monitored system
  * set the time when the values is pushed to the T queue
* The converter does not change the validity but it
  * set the time when the value has been pulled from the queue
  * set the time when the value has been converted in a ```IASValue```
  * set the value when the ```IASValue``` is pushed into the IO queue
* The DASU updates the validity of each ```IASValue``` it receives _before_ sending the values to the ASCEs to produce the alarm or the sythetic parameter
  * If the validity is not reliable, it is not changed
  * if it is reliable then the times are used to determine if it is still valid and if it is not he case, it is marked as unreliable

Note that the DASU produces the output even if its input are invalid: in that case the output itself is marked as invalid and the operator will be informed by a proper color coding

# Visualization of the validity

A reliable value (alarm or synthetic parameter) is represented by its assigned colors. 
For example green if in nominal state and red if in alarm state.

The color or visualization of the values must be changed if not reliable so that operators immediately get such information.

Note that on top of the alarm being set or clear and the validity, the color is also determined by the operational mode.