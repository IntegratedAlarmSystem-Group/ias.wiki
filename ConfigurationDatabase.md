The CDB stores the full system topology and parameters for the Integrated Alarm System. It is a file-based database under a `CDB/` directory that supports **JSON** (`.json`) and **YAML** (`.yaml`) interchangeably — the format is auto-detected per file, and mixing formats within the same tree is allowed. An RDB (Hibernate/Oracle/PostgreSQL) backend also exists as a fallback, activated when no `-jCdb` flag is given.

**CLI access:** `-jCdb <path>` or `-j <path>` to use JSON/YAML; `-cdbClass <class>` for a custom Java `CdbReader` implementation.

Enum `CdbFolders` in `Cdb/src/main/java/org/eso/ias/cdb/structuredtext/CdbFolders.java` defines the nine recognized subdirectories.

# CDB on files

## CDB Readers (`CdbReaderFactory`)

Three backends, selected by CLI parameters:

| Priority | Flag | Backend |
|---|---|---|
| 1 | `-cdbClass <class>` | Custom Java `CdbReader` (dynamic instantiation) |
| 2 | `-jCdb <path>` or `-j <path>` | JSON/YAML structured-text reader |
| 3 | (none) | RDB (Hibernate) — default fallback - deprecated |

## Directory Layout

```
CDB/
  ias.json                       — global IAS configuration
  SUPERVISOR/<SupID>.json        — supervisor instances
  DASU/<DasuID>.json             — distributed alarm supernodes
  ASCE/<AsceID>.json             — computing elements
  IASIO/iasios.json              — I/O point registry
  TF/tfs.json                    — transfer function classes
  TEMPLATE/templates.json        — instance templates
  PLUGIN/<PluginID>.json         — external monitor plugins
  CLIENT/<ClientId>.conf         — client-specific configuration
```

File names encode the entity ID (e.g., `DasuTemperature.json` → ID = `DasuTemperature`). Consolidated files (`ias.json`, `tfs.json`, `templates.json`, `iasios.json`) contain arrays or a single object.

---

## 1. ROOT — `CDB/ias.json`

**Single object.** Global system-wide settings. No cross-references.

| Field | Type | Description |
|---|---|---|
| `logLevel` | String | System-wide log level (`"INFO"`, `"DEBUG"`, `"ERROR"`) |
| `refreshRate` | String | Global refresh interval in seconds |
| `validityThreshold` | String | Seconds before a data point is considered stale |
| `hbFrequency` | String | Heartbeat frequency in seconds |
| `bsdbUrl` | String | Kafka/BSDB backend URL, e.g. `"localhost:9092"` |
| `smtp` | String | Email credentials: `"user:password@smtp.server"` (optional) |
| `props` | Array | Arbitrary `{name, value}` property pairs |

**Example:**
```json
{
  "logLevel": "INFO",
  "refreshRate": "5",
  "validityThreshold": "11",
  "hbFrequency": "10",
  "bsdbUrl": "127.0.0.1:9092",
  "smtp": "acaproni:pswd@smtp.test.org",
  "props": [
    { "name": "PropName1", "value": "PropValue1" }
  ]
}
```

---

## 2. SUPERVISOR — `CDB/SUPERVISOR/<SupID>.json`

**One file per supervisor.** Defines which DASUs to deploy on a given host.

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique supervisor ID |
| `hostName` | String | Hostname where the supervisor runs |
| `logLevel` | String | Per-supervisor log level |
| `dasusToDeploy` | Array | DASU deployment entries |

Each `dasusToDeploy` entry:

| Field | Type | Description |
|---|---|---|
| `dasuId` | String | Reference to a DASU in `CDB/DASU/` |
| `templateId` | String \| null | Reference to a Template, or `null` |
| `instance` | String \| null | Instance number within the template range |

**Example:**
```json
{
  "id": "SupervisorWithTemplates",
  "hostName": "almaias.eso.org",
  "logLevel": "INFO",
  "dasusToDeploy": [
    { "dasuId": "DasuTemplateID1", "templateId": "temp-ID1", "instance": "3" },
    { "dasuId": "Dasu1", "templateId": null, "instance": null }
  ]
}
```

**Cross-references:** `dasuId` → `DASU`, `templateId` → `TEMPLATE`

---

## 3. DASU — `CDB/DASU/<DasuID>.json`

**One file per DASU.** A Distributed Alarm Supernode aggregates outputs from child ASCEs into a single alarm output.

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique DASU ID |
| `asceIDs` | Array<String> | ASCE IDs belonging to this DASU |
| `outputId` | String | IASIO ID for the aggregated alarm output |
| `logLevel` | String (optional) | Per-DASU log level |
| `templateId` | String (optional) | Reference to a Template for instantiation |

**Example:**
```json
{
  "id": "DasuTemperature",
  "asceIDs": ["AsceTemperature"],
  "outputId": "TemperatureAlarm",
  "logLevel": "ERROR"
}
```

**Cross-references:** `asceIDs[]` → `ASCE`, `outputId` → `IASIO`, `templateId` → `TEMPLATE`

---

## 4. ASCE — `CDB/ASCE/<AsceID>.json`

**One file per ASCE.** The fundamental alarm processing unit: reads input IASIOs, applies a Transfer Function, writes an output IASIO.

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique ASCE ID |
| `dasuID` | String | Parent DASU this ASCE belongs to |
| `outputID` | String | IASIO ID written by this ASCE |
| `transferFunctionID` | String | FQCN of the TF class |
| `inputIDs` | Array<String> | IASIO IDs read as inputs |
| `props` | Array | TF config: `{name, value}` pairs (e.g. `"org.eso.ias.tf.minmaxthreshold.highOn": "30"`) |
| `templatedInputs` | Array (optional) | Dynamic inputs: `{iasioId, templateId, instanceNum}` |
| `templateId` | String (optional) | Reference to a Template for instantiation |

**Example:**
```json
{
  "id": "AsceTemperature",
  "dasuID": "DasuTemperature",
  "outputID": "TemperatureAlarm",
  "transferFunctionID": "org.eso.ias.asce.transfer.impls.MinMaxThresholdTF",
  "inputIDs": ["Temperature"],
  "props": [
    { "name": "org.eso.ias.tf.minmaxthreshold.highOn",  "value": "30" },
    { "name": "org.eso.ias.tf.minmaxthreshold.highOff", "value": "15" },
    { "name": "org.eso.ias.tf.minmaxthreshold.lowOn",   "value": "-20" },
    { "name": "org.eso.ias.tf.minmaxthreshold.lowOff",  "value": "-10" }
  ]
}
```

**Cross-references:** `dasuID` → `DASU`, `outputID` → `IASIO`, `inputIDs[]` → `IASIO`, `transferFunctionID` → `TF`, `templatedInputs` → `IASIO` + `TEMPLATE`

---

## 5. IASIO — `CDB/IASIO/iasios.json`

**Consolidated file (array).** Registry of all I/O data points — sensor readings, computed values, and alarm outputs.

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique I/O point ID (e.g. `"Temperature"`, `"/test/alarm8"`) |
| `iasType` | String | Data type: `ALARM`, `BOOLEAN`, `DOUBLE`, `LONG`, `INT`, `SHORT`, `BYTE` |
| `shortDesc` | String (optional) | Human-readable description |
| `docUrl` | String (optional) | Documentation URL |
| `canShelve` | Boolean/String (optional) | Whether alarms can be shelved |
| `sound` | String (optional) | Alarm sound: `"NONE"`, `"TYPE2"`, etc. |
| `emails` | String (optional) | Email addresses for notifications |
| `templateId` | String (optional) | Reference to a Template |

**Example:**
```yaml
---
- id: "OUTID-DASU1"
  shortDesc: "Output ID for DASU1"
  iasType: "ALARM"
  docUrl: "http://wiki.alma.cl/temp"
- id: "Temperature"
  shortDesc: "Temperature input"
  iasType: "DOUBLE"
- id: "SoundInput"
  iasType: "ALARM"
  sound: "TYPE2"
  canShelve: "true"
  emails: "alerts@example.org"
```

**Referenced by:** `DASU.outputId`, `ASCE.outputID`, `ASCE.inputIDs[]`, `PLUGIN.values[].id`

---

## 6. TF — `CDB/TF/tfs.json`

**Consolidated file (array).** Registry of transfer function classes available to ASCEs.

| Field | Type | Description |
|---|---|---|
| `className` | String | FQCN of the TF implementation class |
| `implLang` | String | `"SCALA"` or `"JAVA"` — routes to the correct classloader |

**Example:**
```json
[
  { "className": "org.eso.ias.asce.transfer.impls.MinMaxThresholdTF", "implLang": "SCALA" },
  { "className": "org.eso.ias.transfer.MinMaxBool", "implLang": "JAVA" }
]
```

**Referenced by:** `ASCE.transferFunctionID`

---

## 7. TEMPLATE — `CDB/TEMPLATE/templates.json`

**Consolidated file (array).** Enables bulk instantiation of DASUs/ASCEs/IASIOs by cloning IDs across a numeric range.

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique template ID |
| `min` | String | Minimum instance number (inclusive) |
| `max` | String | Maximum instance number (inclusive) |

When a SUPERVISOR deploys a DASU with a `templateId` + `instance`, the Supervisor generates concrete IDs suffixed with `[!#n!]` for each instance in the `[min, max]` range.

**Example:**
```json
[
  { "id": "temp-ID1", "min": "1", "max": "5" },
  { "id": "temp-ID2", "min": "0", "max": "10" }
]
```

**Referenced by:** `SUPERVISOR.dasusToDeploy[].templateId`, `DASU.templateId`, `ASCE.templateId`, `ASCE.templatedInputs[].templateId`, `IASIO[].templateId`

---

## 8. PLUGIN — `CDB/PLUGIN/<PluginID>.json`

**One file per plugin.** Defines an external data source that polls or receives instrument data and publishes it to the IAS message bus.

| Field | Type | Description |
|---|---|---|
| `id` | String | Unique plugin ID |
| `monitoredSystemId` | String | Monitored system identifier (e.g. `"ACS"`, `"LCU"`) |
| `props` | Array | `{name, value}` plugin-specific configuration |
| `values` | Array | I/O values produced by this plugin |

Each `values` entry:

| Field | Type | Description |
|---|---|---|
| `id` | String | IASIO ID produced by this value |
| `refreshTime` | String | Polling/refresh interval in milliseconds |
| `filter` | String | Filter applied (e.g. `"Average"`) |
| `filterOptions` | String (optional) | Filter parameters (e.g. `"1, 150, 5"`) |

**Example:**
```yaml
---
id: "PluginIDForTesting"
monitoredSystemId: "ACS"
props:
  - name: "a-key"
    value: "itsValue"
values:
  - id: "AlarmID"
    refreshTime: "500"
    filter: "TheFilter"
    filterOptions: "Options"
```

**Cross-references:** `values[].id` → `IASIO`

---

## 9. CLIENT — `CDB/CLIENT/<ClientId>.conf`

**Extension point.** Reserved for client-specific configuration. Convention is `<ClientId>.conf`, but JSON/YAML files are also supported. Schema is not yet fully defined.

---

## Data Flow

```
PLUGIN  →  produces IASIO values
  ↓
ASCE    →  reads input IASIOs, applies TF, writes output IASIO
  ↓
DASU    →  aggregates ASCE outputs into a single alarm IASIO
  ↓
SUPERVISOR → orchestrates deployment of DASUs on a host
```

================

# RDB (deprecated)

Browsing the web for free of charge RDB, it seems that oracle and postgres are the best alternatives (MySQL passed under Oracle' wings but the community now complains that it is too slow fixing bugs and inefficient while postgres is gaining momentum).
I am personally in favor of postgres but considering that we already use oracle in ALMA, the latter could be the best choice.
However note that the free version that Oracle distributes comes with  the [OTN license](http://www.oracle.com/technetwork/licenses/database-11g-express-license-459621.html) that has some limitation. 

If it is not too much work, a separation layer between the database and code would be great as this would allow to develop and run the CDB with postgres and deploy in operation with our licensed oracle database.
Hibernate for mapping java objects to and from RDB seems the best option.

There will be 2 areas in the server: 
* Production: the database to use in operation 
* Test: a database with the configuration for testing with some limitations to keep the tool easy 
    * Only one test is executed at a time
    * The test database is cleaned before running a test
    * The test database is populated with the data provided by the user by means of text file in the test folder of the module to test
    * Possibly the test database is cleaned when the test is over 

Internally, the CDB implementation uses hibernate whose properties are defined in `hibernate.cfg.xml`.

## Installation of Oracle Xe 
You can skip this chapter if want to use the JSON implementation only.

We follow the Oracle xe installation procedure described [here](http://www.davidghedini.com/pg/entry/install_oracle_11g_xe_on): 
* Port 8090 (as 8080 already used by jenkins) 
* Database listener port: 1521, default 
* Initial password for SYS and SYSTEM: oradbSys 
* Oracledb will start at boot 
* The user needs to source `/u01/app/oracle/product/11.2.0/xe/bin/oracle_env.sh` in the bash_profile 
* increase the number of processes: 
```
sqlplus sys/oradbSys as sysdba 
sqlplus>alter system set processes=300 scope=spfile; 
sqlplus>shut immediate; 
sqlplus>startup 
```
We suggest to use this [web page](https://docs.oracle.com/cd/E17781_01/admin.112/e18585/toc.htm#XEGSG109) as a quick oracle guide

Create a user for test (iastest and password test) and one for operations (ias and password operDb) and grant all the rights:
```
sqlplus sys/oradbSys as sysdba; 
create user iastest identified by test; 
grant CREATE SESSION, ALTER SESSION, CREATE DATABASE LINK, CREATE MATERIALIZED VIEW, CREATE PROCEDURE, CREATE PUBLIC SYNONYM, CREATE ROLE, CREATE SEQUENCE, CREATE SYNONYM, CREATE TABLE, CREATE TRIGGER, CREATE TYPE, CREATE VIEW, UNLIMITED TABLESPACE to iastest; 
```

## Tables 

The tables are created by the [CreateTables.sql](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Cdb/src/resources/org/eso/ias/rdb/sql/CreateTables.sql) script.

[[https://github.com/IntegratedAlarmSystem-Group/ias/wiki/img/RCDB.png|alt=Schema of the RDB CDB]]

## IAS 

This table contains global IAS properties
* id PK, string): the identifier of the IAS
* logLevel (String): the log level
* refreshRate (integer): time interval in seconds to resend a value even if its value/mode/validity did not change
* tolerance (integer): delta time (seconds) the clients expect after the refresh rate to invalidate a monitor point
* hbFrequency (integer): time interval (seconds) to periodically send the heartbeat

The log level will be used by all other components unless overridden locally i.e. a DASU logs at the minimum log level between the log level defined in the IAS and those defined in the DASU.
The log level defaults is set in the logback config file.

## TEMPLATE_DEF

The definition of a template that states the min and max number of the instances:
* template_id (PK, String): the identifier of the template
* min (integer): the min number of a possible instance
* man (integer): the max number of a possible instance

For a given template, the possible concrete instances belogn to [min, max]. See the replication chapter for further details.

## SUPERVISOR 

The supervisor is needed if we want to allow to run more than one DASU in a single JVM. In principle if we are happy with only one DASU running as a single process we could simplify the deployment. 
* supervisor_id: (PK, String) unique identifier 
* hostName: the Host to run the JVM process
* logLevel (String): the log level

## DASUS_TO_DEPLOY

The DASUS to deploy in a supervisor
* id (PK, integer): the identifier
* supervisor_id (FK, String): the supervisor to deploy the DASU into
* dasu_id (FK, string): the identifier of the DASU to deploy
* template_id (FK, string, optional): the ID of the template, if any
* instance (integer): the number of  the instance if the DASU is generated out of a template

The instance must be not null when the template_id is not null. The instance must also belong to the [min,max] interval defined in the template.

## DASU 

The following fields needs to be stored for each DASU 
* dasu_id: (PK, String) the unique identifier of the DASU
* logLevel(String): the log level
* output_id: (FK, String) the ID of the IASIO produced buy the DASU (note that it matches with the output produced by one ASCE running in the DASU)
* template_id (FK, string, optional): the ID of the template, if any

## TRANSFER_FUNC
* className_id (PK, String): the name of the class
* implLang: the implementation language of the class to run (can be either scala or java)

## ASCE 

The following fields need to be stored for each ASCE 
* asce_id: (PK, String) the unique identifier of the ASCE
* dasu_id: (FK, String) the ID of the DASU where the ASCE runs
* outputt_id: (FK, String) the ID of the IASIO produced buy this ASCE
* transf_fun_id: (FK, String) the identifier of the transfer function
* template_id (FK, string, optional): the ID of the template, if any

## PROPERTY

The user defined properties in the form name,value to pass java properties around different IAS tools.
* id: (PK, String)
* Name: (string) The name of the property
* Value: (string) the value of the property. The type of this values must be translated by the ASCE when it reads the property. 

## IASIO
* io_id: (PK, String) the unique ID of the IASIO
* shortdesc: (String) human readable description of the monitor point
* iasType: (FK) one of the types recognized by the IAS core
* docUrl (string): the URL to browse the documentation of the alarm
* canShelve (boolean, number(1)): `true` (default) if the alarm can be shelved
* template_id (FK, optional): the ID of the template, if any

## CLIENT_CONFIG
* client_id: the identifier of the client
* config (CLOB): the configuration of the client represented as a string whose format can be selected by each client

# Replication by templates

Very often there is the need to monitor different instances of the same equipment. For example in ALMA there are identical antennas or identical weather stations. 
They are indistinguishable one another and must be monitored in the very same way to generate the very same set of alarms.

The CDB supports the replication in order to simplify the editing of the CDB by means of templates: the user needs to insert only the template. During the startup, the Supervisor translates a template into a concrete item so that at run time there is not distinction if an item has been generated out of a template or not.

In the scope of the IAS, the DASUs with its ASCEs, inputs and output can be templated. In the core it is not possible to distinguish if a DASU has been generated out of the template i.e. the DASUs and the ASCEs do not have any special code to be run when they are generated out of a template.
The only exception is the number of the instance that is needed in transfer function as we will explain later.

A device is represented by one or more DASUs, the ASCEs that run in each DASU, the inputs and finally the output produced by the DASUs. If we need to replicate the monitoring of a device, we need to be able to replicate DASUs, ASCEs and IASIOs (both inputs and outputs). In that case we have to add a template to each of them in the CDB.

The supervisor, knows the DASUs to instantiate and, if they are generated out of a template, it knows the identifier of the template and the instance.
The definition of the template includes the range, [min,max] of the instances that can be generated out of the template: this is mostly to catch errors at deployment time.

Replicated DASUs, ASCEs and IASIOs must all refer to the same template: one ASCE that runs in a DASU must all have the same template of the DASU; if the DASU is not-templated then the ASCEs must also be not-templated.
The output of ASCEs and DASUs is always templated otherwise it would not be possible to distinguish who produced what.

The inputs are a little bit different because even a replicated ASCE could need to receive a non replicated input: i.e. the inputs of an ASCE can be not-template or have the same template of the ASCE (and therefore the same template of the DASU).
It is also possible to define inputs that belong to different templates. Such inputs must be added in the CDB in the templated input instances. More details in [#124](https://github.com/IntegratedAlarmSystem-Group/ias/issues/124).

It is the Supervisor that generates concrete instances of DASUs when a template and a number of instance is provided. The Supervisor basically transform each identifier into a another identifier that includes the number of the instance.
At the time of writing the pattern is to transform the identifier `name` of a instance `n` of a template into `name[!#n!]`: by looking at an identifier it is immediately possible to recognize if it has been generated out of a template.

:exclamation: _sources shall never directly use the pattern of the identifier_ as it could change from one version to another. The [`Identifier`](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/BasicTypes/src/scala/org/eso/ias/types/Identifier.scala) offers methods to deal with templates

More information about templates can be found in [Issue #80](https://github.com/IntegratedAlarmSystem-Group/ias/issues/80) and [Issue #124](https://github.com/IntegratedAlarmSystem-Group/ias/issues/124).

## Transfer function for templates

The transfer function gets a map of inputs and outputs that depends on the number of instance i.e. known only at run-time.
The typical usage to get a input is to access the map passing the identifier of the IASValue in input.

As we already said, the instance `n` of an ASCE can get non templated inputs, or templated inputs of the same instance `n` or even templated inputs of another instance (templated input instances).
The code of the TF does not need to know if a IASValue is templated or not because scala and java APIs provide a method just for that: `getValue(...)` that returns the IASValue in input being the ASCE or the input itself templated or not templated.

We _strongly_ recommend to get the inputs by calling `getValue(...)` instead of accessing the map directly.

However, there could be cases where this is not needed like the `MinMaxThreshold` that expects to receive only one input and does not really care if it is generated out of a template or not. Tis rule generally applies to generic, reusable transfer functions.

# Using python with the CDB (oracle implementation)

Version 5 introduced a set of classes to access the CDB in the oracle server.
You need to have [cx_Oracle](http://www.oracle.com/technetwork/articles/dsl/python-091105.html) installed.
You can find [here](https://cx-oracle.readthedocs.io/en/latest/installation.html#installing-cx-oracle-on-linux) the installation instructions.
We use the [Alchemy](http://www.sqlalchemy.org/) ORM to provide a mapping between database tables and python.
You need to install the [oracle instant client](http://www.oracle.com/technetwork/database/database-technologies/instant-client/downloads/index.html) that is required by cx_Oracle; we are currently using `oracle-instantclient11.2-basiclite-11.2.0.4.0-1.x86_64.rpm`.

# External `CdbReader` implementations.

As of Release 11, we discovered that some customer of the IAS wants to read the IAS configuration from their proprietary tools instead of using JSON or RDB.
They can do that by providing their implementation of the [`CdbReader`](https://github.com/IntegratedAlarmSystem-Group/ias/blob/develop/Cdb/src/main/java/org/eso/ias/cdb/CdbReader.java) that msut also be used by the core of the IAS i.e. Converters, Supervisors and so on.

Follow these steps to provide a custom implementation of the `CdbReader`:
- provide your implementation of the `CdbReader`in a jar file, for example `net.third.party.cdb.Reader`
- put the jar (and all its deps) in the desired folder, lets call is `ExtJar`
- define the `IAS_EXTERNAL_JARS` environment variabl to point to the `ExtJar`
- run IAS tools with the following in the command line: `-cdbClass net.third.party.cdb.Reader`

See [Issue #178](https://github.com/IntegratedAlarmSystem-Group/ias/issues/178) for further details.