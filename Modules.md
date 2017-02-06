Modules are divided into four main types.
* [[Hardware Interface]]

The interface does all the communication with external hardware. For example: it can be used to communicate with an Arduino through the serial port.
* [[Controller|Controller & Sensor]]

The controller send certain data to the corresponding hardware interface to make the hardware do something.
* [[Sensor|Controller & Sensor]]

Sensors can be used to continuously read data from an hardware interface and convert it to usable data.
* [[Trigger]]

A trigger can be linked to both a controller and sensor and is there to create the binding between them. For example: when the doorbell is pressed, make a light turn on.

The following is an example of the most basic module, this might be a good template to use.
``` Python
from Domo.Modules import *

class MyModule(ModuleBase):
	def OnEnable(self):
		pass

	def OnDisable(self):
		pass
```

The OnEnable gets called when the module gets activated. This should be used instead of the usual constructor. This is because everything should be initialized internally at this point and if a package gets reloaded, this will be called again.
The OnDisable gets called when the program shuts down or when a package gets unloaded. Calls to other modules might not work as you want since their OnDisable might have already be called.

To manually get a reference to another module, you can do the following:
``` python
var = self.GetModuleReference[ModuleBase](MyModuleType)
```
This can be called from any module instance.