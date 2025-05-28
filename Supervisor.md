The Supervisor is the container of of the DASU: it allows to run more DASUs in the same JVM.

The implementation of the Supervisor is not very complex: it consists, in fact, of only one scala source.

The Supervisor takes the configuration from the CDB to instanziate the DASUs to run then builds a map of the IDs of the IASIOs needed by each of the DASUs.

The Supervisor connects to the BSDB to consume the IASIOs produced by the plugin (actually from the Converters) and by other DASUs and forwards them to the DASUs.
The Supervisor catches the IASIOs produced by its DASUs and publishes them in the BSDB.

To get IASIOs from the BSDB and to put the outputs in the BSDB, the Supervisor needs an `InputSubscriber`and an `OutputPublisher` in the constructor.
Note that they are the same interfaces that the DASUs expect in their constructor. In fact, the Supervisor uses the implementations defined in the DistributedUnit module.

With this trick it is possible to run the DASUs as stand alone processes instead of being built by a Supervisor.
The Supervisor itself implements the `OutputPublisher`and `InputSubscriber` interfaces to pass to the constructor of the DASUs. In this way the DASUs publishes the outputs in the Supervisor interface and the Supervisor, in turn, forward them to its publisher i.e. to kafka BSDB. There is almost no computation in the forwarding.
The Supervisor gets the data from its consumer i.e. from the Kafka BSDB, and forward them to the listeners of the DASUs. The only computation consists in partitioning the received IASIOs to send them only to the DASUs that expect such inputs.

# Performances

The Supervisor instantiates a thread for each DASU to let it produce the output from the inputs (@see [#248](https://github.com/IntegratedAlarmSystem-Group/ias/issues/248)): the DASUs generate the outputs concurrently.
The Supervisor has a pool of threads whose size is set in the CDB setting the optional parameter `maxThreads` (default 512): whenever it has to send the inputs o the DAUS, it gets a thread from the pool and assign the task of producing the output to that thread.
The production of the output by the DASUs is triggered by the reception of new inputs. To avoid that the the DASUs run too often there time that the Supervisor waits before two consecutive runs of the DASU. Such parameter, `throttlingTime` can be customized in the CDB (default 250ms).

The number of DASUs deployed in the Supervisor affects its performances. As a rule of thumb, DASUs that generate output that is used by other DASUs shall not be deployed in the same Supervisor. See also the discussion in [[Scalability]].

# Properties

The Supervisor accepts the following properties that forwards to each DASU:

| Property | Default Value | Type | Meaning |
| -------- | --------------| ---- | ------- |
| `ias.supervisor.autosend.time` | 5 | Integer>0 | The time interval (secs) to automatic send the last calculated output |
| `ias.supervisor.autosend.validity.threshold` | 15 | Integer>=0 | The threshold (secs) to mark an input invalid |

