Wiki page for organizing the demo scheduled for Feb the 5th, 2018 at ALMA/ESo in Vitacura.

# Action items and tasks

- :white_check_mark: Ale to setup an account for INRIA in pc017892
- :white_check_mark: Ale to install and configure the tools (kafka, zookeeper...)
- :white_check_mark: Ale to implement the filtering by type of `IASValue` - [Issue #46](https://github.com/IntegratedAlarmSystem-Group/ias/issues/46)
- Ale to prepare a release for the demo when the web server sender is finished
- :white_check_mark: Sebastian, Jazmine and Maximiliano to close the web server sender - [Issue #41](https://github.com/IntegratedAlarmSystem-Group/ias/issues/41)
- :white_check_mark: Install ad configure the weather station plugin
- :white_check_mark: (decided to go for the regular tabular view with 1 alarm per row) Sebastian  & C.: if possible and have time, setup a the tabular view with one row for each monitored weather station: one column for each alarm to show
  - I just realized that Cristobal´s plugin reads all the monitor point provided by the weather station but this is too much: we need to get only the monitor point to generate alarms. In fact, the alarm system is not a replica of a weather panel.

# Notes
- We will use the JSON CDB for the demo

# Setup
- `IAS_ROOT=/home/ias/IasRoot` is the folder with the binaries of the core
  - the IAS_ROOT can be re-used by ias-eso and ias-inria without the need to rebuild the core