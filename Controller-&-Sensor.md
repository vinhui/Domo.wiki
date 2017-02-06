In both the controller and sensor classes are the following functions available:
* self.SendData([[IRawDataObject]])
* self.SendDataRaw(byte[])
* self.ReadData([[IRawDataObject]])
* self.ReadDataRaw(byte[])

Both the read functions return a boolean that determines if the read was a success (e.g. there was something to read and didn't fail).
The object that that gets passed to the read functions will be filled with data if the read was successful. For example:
``` python
if self.hardwareInterface.hasDataAvailable:
    myObj = MyRawDataObject()
    self.ReadData(myObj)
    # myObj is now filled with data

# OR
if self.hardwareInterface.hasDataAvailable:
    myObj = []
    self.ReadDataRaw(myObj)
    # myObj is now filled with data
```

The read/send functions might not work depending on the `HardwareInterface.readWriteMode` and you should always check if the hardware interface is initialized (`self.hardwareInterface.isInitialized`).

## Controller
The function of a controller is to tell hardware to do a certain thing.
This can be as simple as telling a light to turn on.

An example of a basic controller module:
``` python
from Domo.Modules import *

class MyController(ControllerModule):
    def OnEnable(self):
        # The following can be ignored if this controller doesn't depend on an interface
        ControllerModule.init(self, AnHardwareInterfaceIDependOn)
        # To use the self.hardwareInterface, you have to call the init function as seen in the previous line
        self.hardwareInterface.SendData(None)
        pass

    def OnDisable(self):
        pass
```

## Sensor
The function of a sensor is to read data from hardware.
The template for a sensor would be the same as for the controller, but inherits from `SensorModule` instead of `ControllerModule`.