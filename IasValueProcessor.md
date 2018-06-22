# IasValueProcessor

The IasValueProcessor is a kafka sink tool that gets all the IasValues published in the BSDB and processes them lik for example notify registered users when an alarm is set or cleared or send the value to the LTDB.

The IasValueProcessor is a kafka consumer that forwards the values to one or more listeners for processing. The values read from the BSDB are not sent one by one to the processors but buffered in a list whose minimum size can be customized by setting the `org.eso.ias.valueprocessor.thread.minsize` java property property. The processing is also periodically triggered. If this property is 1 then one thread per listener is spwaned to process only one received IasValue. If it is set to _n_ then one thread is created to process a set of _n_ values.

The `IasValueListener` detect and logs the name of the slowest threads. The warning is issued if the queue of IasValues waiting in the queue to be processed grows too much. At the same time the tool detects the threads that take too much time and logs their IDs. Finally, it kill threads that do not terminate after a timeout

The processors accepts the following properties to override the values read from the CDB

| Property | Default Value | Type | Meaning |
| -------- | --------------| ---- | ------- |
| `org.eso.ias.kafka.brokers` | localhost:9092 | String | kafka brokers |
| `org.eso.ias.valueprocessor.thread.minsize` | 50 | Integer | The size of the list of IasValues to process |
| `org.eso.ias.valueprocessor.thread.timeout` | 3 | Integer | The time (secs) to wait for thread termination |
| `org.eso.ias.valueprocessor.thread.periodic.time` | 500 | Integer | The frequency of the periodic processing of values |
| `org.eso.ias.valueprocessor.thread.killafter` | 60 | Int | Kill threads that do not terminate in this number of seconds |
| `org.eso.ias.valueprocessor.maxbufsize` | 100000 | Int | Max size of the buffer to save unprocessed values |
| `org.eso.ias.valueprocessor.log.throttling` | 5 | Int | Log throttling time in seconds |
| `org.eso.ias.valueprocessor.log.warningbuffersize` | 25000 | Int | If the number of non processed values is greater this vale the process logs messages |then 