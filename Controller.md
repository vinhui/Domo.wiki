The function of a controller is to tell hardware to do a certain thing.
This can be as simple as telling a light to turn on.

An example of a basic controller module:
``` python
from Domo.Modules import *

class MyController(ControllerModule):
    def OnEnable(self):
        # The following can be ignored if this controller doesn't depend on an interface
        ControllerModule.init(self, AnHardwareInterfaceIDependOn)
        self.hardwareInterface.SendData(None)
        pass

    def OnDisable(self):
        pass
```

In the class, the following functions are available:
* SendData(IRawDataObject)
* SendDataRaw(byte[])
* ReadData(IRawDataObject())
* ReadDataRaw(myByteList)

Both the read functions return a boolean that determines if the read was a success. If there was nothing to read, it should not be a success.