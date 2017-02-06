Trigger modules are the modules that actually responsible for gluing sensors and controller together. 

Trigger modules can inherit from 3 types: 
* `TriggerModule`
* `ControllerTriggerModule` 
* `SensorTriggerModule`

The `init` function of the `TriggerModule` takes 2 arguments, a `SensorModule` and a `TriggerModule`. The other 2 types' `init` function only take 1 argument. The `ControllerTriggerModule` takes a `TriggerModule` and the `SensorTriggerModule` takes a `SensorModule`.

A basic template for a trigger that depends on a controller and sensor:
``` python
from Domo.Modules import *

class MyTrigger(TriggerModule):
	def __init__(self):
		ControllerTriggerModule.init(self, MySensorType, MyControllerType)
		pass

	def OnEnable(self):
		if self.sensor.isTrue:
			self.controller.doStuff()
		pass

	def OnDisable(self):
		pass
```