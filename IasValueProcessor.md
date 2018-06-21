# IasValueProcessor

The IasValueProcessor is a kafka sink tool that gets all the IasValues published in the BSDB and processes them lik for example notify registered users when an alarm is set or cleared or send the value to the LTDB.

The IasValueProcessor is a kafka consumer that forwards the values to one or more listeners for processing. The values read from the BSDB are not sent one by one to the processors but buffered in a list whose minimum size can be customized by a property. The processing is also periodically triggered.

The processors accepts the following properties to override the values read from the CDB

| Property | Default Value | Type | Meaning |
| -------- | --------------| ---- | ------- |
| `org.eso.ias.kafka.brokers` | localhost:9092 | String | kafka brokers |
| `org.eso.ias.valueprocessor.minsize` | 10 | Integer | The size of the list of IasValues to process |
| `org.eso.ias.valueprocessor. periodic.process.time` | 500 | Integer | The frequency of the periodic processing of values |