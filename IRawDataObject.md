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