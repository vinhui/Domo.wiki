By default there is an API running on http://127.0.0.1:80/api/ where modules can register to get a call when a certain key is used.

For example: when a there is a listener registered for key `test`, it gets called when a user goes to http://127.0.0.1:80/api/test/.

An example for registering a listener:
``` python
from Domo.Modules import *
from Domo.API import ApiManager, ApiResponse

class MyTrigger(TriggerModule):
	def OnEnable(self):
		ApiManager.RegisterListener("foo", self.apiListenerA)
		ApiManager.RegisterListener("bar", self.apiListenerB)
		pass

	def OnDisable(self):
		pass

	def apiListenerA(self, request):
		d = { "foo":"bar" }
		return ApiResponse.Success(Dictionary[str,object](d))
		pass

	def apiListenerB(self, request):
		# this listener will loop back all the arguments given in the request
		return ApiResponse.Success(Dictionary[str,object](request.arguments))
		pass
```

If running the previous example, going to http://127.0.0.1:80/api/foo would result in:
``` json
{
	"code" : 0,
	"success" : true,
	"data" : {
		"foo" : "bar"
	}
}
```

and going to http://127.0.0.1:80/api/bar?a=b&c=d would result in:
``` json
{
	"code" : 0,
	"success" : true,
	"data" : {
		"a" : "b",
		"c" : "d"
	}
}
```