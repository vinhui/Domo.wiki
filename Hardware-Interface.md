The general purpose of the hardware interface is to create a standardized gateway to communicate with the hardware directly.

The base file for an hardware interface is as following:

``` python
from Domo.Modules import *

class MyModule(HardwareInterfaceModule):
    def OnEnable(self):
        self.readWriteMode = ReadWriteMode.Both
        self.isInitialized = True
        pass

    def OnDisable(self):
        pass

    def SendDataRaw(self, data):
        pass

    def ReadDataRaw(self, data):
        pass
```

If you set the `self.readWriteMode` to read, you don't need the SendDataRaw, and vice versa.
The `ReadDataRaw()` method should return a boolean that states if reading was a success. If there was nothing to read, it should not count as successful.

Be sure to set `self.hasDataAvailable` if there is data available for reading.