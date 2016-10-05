The power supply of devices (e.g. laser scanner, kinect...) that are connected to the base
can be individually controlled. For that a <kobuki_msgs/ExternalPower> message needs to be 
published to the topic </mobile_base/commands/external_power>.

The <ExternalPower> message needs to contain two uint8 number attributes: <source> and <state>.

<source> should be the id of one of the following power sources:
* 3,3V 1A   0
* 4V 1A     1
* 12V 5A    2
* 12V 1,5A  3

<state> is to be set to either 0 (OFF) or 1 (ON).


