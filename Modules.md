Modules are divided into four main types.
* Hardware Interface

The interface does all the communication with external hardware. For example: it can be used to communicate with an Arduino through the serial port.
* Controller

The controller send certain data to the corresponding hardware interface to make the hardware do something.
* Sensor

Sensors can be used to continuously read data from an hardware interface and convert it to usable data.
* Trigger

A trigger can be linked to both a controller and sensor and is there to create the binding between them. For example: when the doorbell is pressed, make a light turn on.