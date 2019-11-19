Since v11 it is possible to write the transfer functions in python (@see [#165](https://github.com/IntegratedAlarmSystem-Group/ias/issues/165)).

Internally a java object loads the python code and delegates to it the execution of the transfer function. The python code 
is a class that extends [TransferFunction](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/CompElement/src/main/python/IasTransferFunction/TransferFunction.py). An example is provided by the [MinMaxThreshold](https://github.com/IntegratedAlarmSystem-Group/ias/blob/feature/PythonTF-Issue%23165/CompElement/src/main/python/IasTransferFunction/Impls/MinMaxThreshold.py).

## Prerequisite
In the actual implementation the python TF is executed by java by means of [jep](https://github.com/ninia/jep/wiki).