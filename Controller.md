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
* ReadData(IRawDataObject)
* ReadDataRaw(byte[])

An `IRawDataObject` is an object that implements the `IRawDataObject` interface. 
An example of such an object is as following:
``` python
class ArduinoData(IRawDataObject):
	startLed = 0
	endLed = 0
	r = 0
	g = 0
	b = 0

	outString = None

	def __init__(self, start, end, r, g, b):
		self.startLed = start
		self.endLed = end
		self.r = r
		self.g = g
		self.b = b
		pass

	def Read(self, reader):
		self.outString = reader.ReadString()
		pass

	def Write(self, writer):
		bytes = []
		bytes.append(clamp(self.startLed, 0, 255))
		bytes.append(clamp(self.endLed, 0, 255))
		bytes.append(clamp(self.r, 0, 255))
		bytes.append(clamp(self.g, 0, 255))
		bytes.append(clamp(self.b, 0, 255))

		a = Array[Byte](bytes)
		writer.Write(a)
		pass
```

The reader object that gets passed to the `Read()` function is a [BinaryReader](https://msdn.microsoft.com/en-us/library/system.io.binaryreader%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396) object.
The writer object in `Write()` is a [BinaryWriter](https://msdn.microsoft.com/en-us/library/system.io.binarywriter(v=vs.110).aspx).

Both the read functions return a boolean that determines if the read was a success (e.g. there was something to read and didn't fail).
The object that that gets passed to the read functions will be filled with data if the read was successful. For example:
``` python
myObj = DataObject()
self.ReadData(myObj)
# myObj is now filled with the correct data
```