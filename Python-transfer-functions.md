# PyTfServer — Python Transfer Functions via gRPC

IAS offers the possibility to execute transfer function written in python, a feature useful for prototyping and testing.
Since v13.2.3, Python transfer functions run in a separate process (`iasPyTfServer`) and communicate with the IAS Supervisor over gRPC. A single PyTfServer instance serves all Python ASCEs of a single Supervisor.

## Architecture

The ASCE delegates the execution of the python TF to a python server to which it communicates through gRPC.

```
Supervisor → DASU → ASCE → GrpcPythonExecutor (Scala) —gRPC→ PyTfServer

iasPyTfServer process  (localhost:50051)
└── gRPC Server
    └── PyTfService
        └── TfManager  →  TF instances (one per ASCE, keyed by runningId)
```

One PyTfServer per Supervisor. Only one gRPC channel per Python ASCE.
At startup the Supervisor checks if the python server is running (ping) and terminates
immediately if the server does not reply: the python TF server must be running before starting the 
Supervisors that communicate with it.

If the python TF server is killed, the Supervisor cannot execute the python TFs: the computing elements with python TFs
are marked as broken and stop producing the output.
To recover from this situation the Supervisor must be restarted, after running the python TF server.

One PyTfServer can run Python TFs on behalf of one or more Supervisors.

---

## Deploying PyTfServer

### Starting the server

```bash
iasPyTfServer [-p PORT] [-i ID] [-c CDB] [-b BSDBURL] [-f HBFREQ]
```

| Option | Description | Default |
|---|---|---|
| `-p` / `--port` | TCP port to listen on | `50051` |
| `-i` / `--id` | Server instance identifier | `PyTfServer-<hostname>-<port>` |
| `-c` / `--jcdb` | Parent folder of the IAS CDB (resolves Kafka brokers and heartbeat frequency) | None |
| `-b` / `--bsdburl` | Kafka bootstrap URL (`server:port,...`). Overrides `--jcdb` | localhost:9092 |
| `-f` / `--hbfrequency` | Heartbeat interval in seconds (0 disables) | CDB value, then 5 |

The server binds to `localhost` only. It publishes IAS heartbeats to Kafka when `-c` or `-b` is set and the heartbeat frequency is greater than 0.

**Example:**

```bash
iasPyTfServer -p 50051 -c /path/to/CDB_parent_folder
```

### Stopping the server

Send SIGINT (Ctrl-C). The server transitions to EXITING state, closes the heartbeat engine, and stops the gRPC server gracefully.

---

## CDB Configuration

### Supervisor

Add the `pyTfServerAddr` field to the the Supervisor CDB entry. The format must be `host:port`.

```json
{
    "id": "supervisor",
    "hostName": "localhost",
    "logLevel": "INFO",
    "pyTfServerAddr": "localhost:50051",
    "dasusToDeploy": [
        { "dasuId": "my_dasu", "templateId": null, "instance": null }
    ]
}
```

- If `pyTfServerAddr` is present, the Supervisor pings the PyTfServer on startup and fails fast if the server is unreachable.
- If any ASCE under the Supervisor uses a Python TF, `pyTfServerAddr` **must** be defined. The CdbChecker validates this.
- If no Python TF is used, omit `pyTfServerAddr`.

The address is propagated automatically: Supervisor → DASU → ASCE → GrpcPythonExecutor.

### TF Registry

Register the Python TF in the TF table with `"implLang": "PYTHON"`:

```json
{
    "className": "IasTransferFunction.MinMaxThreshold",
    "implLang": "PYTHON"
}
```

The `className` is the Python module path (no `.py` extension).

### ASCE

No special configuration beyond the standard ASCE fields. The TF class name and `implLang` in the TF registry determine whether the ASCE uses gRPC.

"transferFunctionID" must match with the "className" of the python TF in the TF table.

```json
{
    "id": "my_asce",
    "dasuID": "my_dasu",
    "outputID": "my_alarm",
    "inputIDs": ["my_input"],
    "transferFunctionID": "IasTransferFunction.MinMaxThreshold",
    "props": [
        { "name": "HighOn", "value": "40" },
        { "name": "HighOff", "value": "35" },
        { "name": "LowOn", "value": "-20" },
        { "name": "LowOff", "value": "-10" },
        { "name": "Priority", "value": "HIGH" }
    ]
}
```

---

## Writing a Python Transfer Function

A Python TF must extend `IasTransferFunction.TransferFunction` and implement at minimum `initialize()` and `eval()`. It may optionally implement `shutdown()`.

```python
import logging
from IasTransferFunction.TransferFunction import TransferFunction


class MyTransferFunction(TransferFunction):
    def __init__(self, asceId, asceRunningId, validityTimeFrame, props, instance):
        super().__init__(asceId, asceRunningId, validityTimeFrame, props, instance)

    def initialize(self, inputsInfo, outputInfo):
        """Called once after construction. inputsInfo is a list of IasioInfo (id + iasType)
        and outputInfo is a single IasioInfo."""
        pass

    def eval(self, compInputs, actualOutput):
        """Compute the new output. compInputs is a dict of IASIOs in input keyed by ID.
        actualOutput is the IASIO computed at the previous iteration.
        Return the updated actualOutput (modify it, do not build a new IASIO)."""
        return actualOutput

    def shutdown(self):
        """Called before the TF is destroyed."""
        pass
```

Key points:

- `initialize()` receives `IasioInfo` objects with `.id` and `.iasType` attributes. Use it to validate input/output types.
- `eval()` receives a dict of `IASIO` objects keyed by their ID. Use `getValue(inputs, id, instance)` to resolve templated input IDs.
- Modify and return `actualOutput` using its builder methods (`updateValue()`, `updateProps()`, `updateMode()`) rather than creating a new object.
- The TF is stateful. Initialize variables in `__init__` or `initialize()`; do not re-read resources in every `eval()` call.
- Python TFs are intended for prototyping. For production deployment, use the Scala equivalent for better performance.

A complete reference implementation is `MinMaxThreshold.py` (single numeric input, ALARM output).

---

## Built-in Python Transfer Functions

### MinMaxThreshold

Produces an alarm when a numeric input exceeds configurable thresholds with hysteresis.

- **Input:** one numeric IASIO (DOUBLE, FLOAT, INT, BYTE, LONG, SHORT)
- **Output:** ALARM

| Property | Description |
|---|---|
| `HighOn` | Value above which the alarm sets |
| `HighOff` | Value below which a SET high alarm clears |
| `LowOn` | Value below which the alarm sets |
| `LowOff` | Value above which a SET low alarm clears |
| `Priority` | Priority of the alarm (e.g. `HIGH`) |

### MultiplicityThreshold

Produces an alarm when the number of SET alarm inputs meets or exceeds a threshold.

- **Input:** one or more ALARM IASIOs
- **Output:** ALARM

| Property | Description |
|---|---|
| `org.eso.ias.tf.multiplicity.threshold` | Number of SET inputs required to activate the output alarm |
| `org.eso.ias.tf.alarm.priority` | Priority of the output alarm (defaults to highest priority among inputs) |

Properties of SET inputs are propagated and merged into the output. Property `IdsOfAlarmsSet` lists which inputs are SET.

---

## gRPC Call Timeout

All gRPC calls (Initialize, Eval, Shutdown, Ping) have a configurable deadline. If PyTfServer does not respond within the deadline, the call fails with `DEADLINE_EXCEEDED` and the affected ASCE transitions to `TFBroken`.

**Default:** 5 seconds.

Override via the Java system property:

```bash
-Dorg.eso.ias.rpc.timeout=10
```

(when launching the Supervisor)

---

## Operational Notes

- Start PyTfServer before the Supervisor. The Supervisor pings the server on startup and aborts if the server is unreachable and any Python TF is configured.
- If PyTfServer stops while the Supervisor is running, the next gRPC call from a Python ASCE will fail. The ASCE transitions to `TFBroken` and cannot recover within the same Supervisor session. You must restart the PyTfServer first, then restart the Supervisor.
- The `shutdown()` call from gRPC is resilient: if PyTfServer is already dead when the Supervisor terminates, the error is logged and the gRPC channel is cleaned up locally without affecting other ASCEs.
- When PyTfServer restarts fresh, the `TfManager` auto-cleans any orphaned TF instances from the previous session during `initialize()` of each ASCE.

---

## Mixed-Language Supervisors

A single Supervisor can run Scala, Java, and Python TFs simultaneously. Scala/Java TFs run natively within the JVM. Python TFs execute on PyTfServer via gRPC. There is no performance impact on Scala/Java ASCEs regardless of the gRPC call timeout or PyTfServer availability.

The DASU runs the TFs of its ASCEs sequentially: the latency (i.e. the time elapsed from the moment the DASU receives the inputs to the point in time when it produces the output) is the sum of the latency of all the ASCEs. A Python TF in an ASCE of the DASU increases the latency of the DASU.

The Supervisor runs its DASUs concurrently: if a DASU does not run python TFs then it is not slowed by python TFs executed by other DASUs.

**Example configuration (from integration tests):**

| ASCE | TF | Language |
|---|---|---|
| `pytf_minmax_a` | `IasTransferFunction.MinMaxThreshold` | Python |
| `pytf_multi_a` | `IasTransferFunction.MultiplicityThreshold` | Python |
| `bool_alarm_a` | `org.eso.ias.transfer.BoolToAlarm` | Scala |

All three ASCEs can coexist in the same Supervisor, with the Scala ASCE unaffected by PyTfServer liveness.

# Old IAS releases

Older IAS releases use jep to execute pyhtoon transfer functions (@see [#165](https://github.com/IntegratedAlarmSystem-Group/ias/issues/165)).

Internally a java object loads the python code and delegates to it the execution of the transfer function. The python code 
is a class that extends [TransferFunction](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/CompElement/src/main/python/IasTransferFunction/TransferFunction.py). An example is provided by the [MinMaxThreshold](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/CompElement/src/main/python/IasTransferFunction/Impls/MinMaxThreshold.py).

At run-time, the computing element loads a special java transfer function, [PythonExecutorTF](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/CompElement/src/main/java/org/eso/ias/asce/transfer/PythonExecutorTF.java) that delegates each call to the python code.
Before running each method, the java parameters are translated into proper python objects and when the python code returns a value, it is translated back to a java object before being communicated to the computing element.
For this reason execution of the python TF is the less performant method provided by the IAS: the most performant is the native scala, java is a bit slower due to the translation of scala data structures into java; python is even slower because of the translation of java data structures in python data structures.

## Java/scala data types mapping to python

The IAS supports a definite set of data types as defined in [IASTypes](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/BasicTypes/src/main/java/org/eso/ias/types/IASTypes.java). 
The following table explains how scala and java datatype are mapped to python

| IAS type | python |
| -------- | ------ |
| LONG, INT, SHORT, BYTE, TIMESTAMP | int |
| DOUBLE, FLOAT | float |
| BOOLEAN | `True`, `False` |
| CHAR, STRING | str |
| ARRAYOFLONGS | List[int] |
| ARRAYOFDOUBLES | List[float] |
| ALARM | [Alarm](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/BasicTypes/src/main/python/IasBasicTypes/Alarm.py) |

The TIMESTAMP is a long with the same meaning of java: the difference, measured in milliseconds, between the current time and midnight, January 1, 1970 UTC.

The python [Alarm](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/BasicTypes/src/main/python/IasBasicTypes/Alarm.py) is an enumerated.