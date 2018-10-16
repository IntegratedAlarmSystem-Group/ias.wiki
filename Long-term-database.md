# LTDBFeeder
`LtdbFeeder` is the process in charge of saving IAS values in the LTDB; internally it uses the [[IasValueProcessor]].

It saves all the values published in the core topic into Cassandra. Feeding the IAS with values read from Cassandra would allow to re-play real situation and can be a useful tool for debugging (not yet implemented).

The feeder saves all the IAS Values without any computation. The normal functioning is to save everything on the database but it is possible to configure the feeder to save values on change only. However for the architecture of the IAS this modality is highly discouraged especially before the system is fully operational and very well debugged. For example using the on-change mode would not allow to detect if a plugin or a converter went offline just because the values produced by them have not been saved in the database.

The process accepts the following java properties:

| Property | Default Value | Type | Meaning |
| -------- | --------------| ---- | ------- |
| org.eso.ias.ltdb.onchange | False | Boolean | Activate/deactivate the saving on-change |