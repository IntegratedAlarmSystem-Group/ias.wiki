# IasValueProcessor

The IasValueProcessor is a kafka sink tool that gets all the IasValues published in the BSDB and processes them lik for example notify registered users when an alarm is set or cleared or send the value to the LTDB.

The IasValueProcessor is a kafka consumer that forwards the values to one or more listeners for processing. The values are not sent one by one but in a list whose size can be customized by a property

The processors accepts the following properties to override the values read from the CDB

| Property | Default Value | Type | Meaning |
| -------- | --------------| ---- | ------- |
| `org.eso.ias.kafka.brokers` | localhost:9092 | String | kafka brokers |
| `org.eso.ias.valueprocessor.size` | 10 | Integer | The size of the list of IasValues to process |