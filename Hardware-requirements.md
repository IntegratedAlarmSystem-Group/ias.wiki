From the requirements, the IAS must cope with 50K alarms and 10k synthetic parameters. Internally synthetic parameters and alarms are indistinguishable so for the sake of this discussion we focus on 60k alarms (also called IASIOs).
60k alarms are produced by elaborating a number of monitor points produced by plugins, number that has not been not specified in the original requirements.

The following table summarizes the IAS configuration in the control room

| *Object type* | *Instances* |
| ------------- | ----------- |
| Alarms | 1025 |
| Monitor points | 625 |
| ASCEs | 68 |
| DASUs | 43 |
| Supervisors | 3 |
| Converters | 1 |
| Sink clients | 2 |


We took the following figures by monitoring the traffic in the BSDB for 1 hours

|     | *plugin topic* | *core topic* |
| --- | -------------- | ------------ |
| # messages | 648474 | 1036789 |
| # bytes produced | 220Mb | 566 Mb |
| longest message | 978 | 8096 |



# Scalability