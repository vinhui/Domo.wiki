By default there is an API running on http://127.0.0.1:80/api/ where modules can register to get a call when a certain key is used.

For example: when a there is a listener registered for key `test`, it gets called when a user goes to http://127.0.0.1:80/api/test/.