# BrewPi2 Communications Protocol

The BrewPi2 communications protocol is a text based protocol.  Valid request commands contain a single character command identifier followed by an optional JSON payload.  Valid request replies are JSON.

e.g. Setting the PID attached to temperature sensor Fermenter1 to 68 degrees. 

Command:

    s{"Fermenter1":68}

Reply:

    {"PIDs":[{"Sensor":"Fermenter1","Kp":5.00,"Ki":0.25,"Kd":-1.50,"setPoint":68.00,"temp":78.35,"PID":693.51,"state":2.00,"heating":1.00,"cooling":0.00,"deadBand":0.00,"PWMScale":1.00,"PWMDutyCycle":255.00},{"Sensor":"Fermenter2","Kp":5.00,"Ki":0.25,"Kd":-1.50,"setPoint":80.00,"temp":78.35,"PID":822.87,"state":2.00,"heating":1.00,"cooling":0.00,"deadBand":0.00,"PWMScale":1.00,"PWMDutyCycle":255.00}]}

## Command Summary
 
* i - Get IP and MAC addresses
* d - Perform device search, returns known devices
* p - List PIDs
* c - List Connections
* l - Current status of all temperature sensors and GPIO ports
* s - Set PID set point
* t - Toggle GPIO output 
* w - Write config to EEPROM
* r - Read config from EEPROM

## Command Detail

### i -Get IP and MAC addresses

### d - Devices

With no payload, 'd' will preform a device search and return all attached devices.  The optional JSON payload allows changing device attributes.  

**Format**

    d{"Devices":[{DEVICENAME:UPDATES},{DEVICENAME:UPDATES},...]}

Where

* DEVICENAME is the name of the device you wish to update
* UPDATES is an array of key-value pairs to update for that device

**UPDATES Format**

    {"SETTING":VALUE,...}

* Name - Device name.(_Note that while the running config allows names of any length, device names are truncated at 19 characters when stored to the BrewPi flash._)
* CorF - Show temperatures in celsius or Fahrenheit (only valid for temperature probes.)
* gpioMode - Sets a GPIO mode.  Valid values are INPUT,	OUTPUT,	INPUT_PULLUP, INPUT_PULLDOWN (only valid for GPIO devices)

e.g.

    d{"Devices":[{"Fermenter1":{"Name":"Ferm1", "CorF":"F"}},{"Ferm1Pump":{"gpioMode":"INPUT"}}]}

### c - Connections

With no payload, 'c' will return all existing connections.  The optional JSON payload allows add/change/remove of connections.  Connections are unique to the output device.  If the payload contains a connection that exists, the existing connection definition will be removed and the new definition from the payload added.

**Format**

    c{"Connections":[{CMD:CONNECTION},{CMD,CONNECTION},...]}

Where

* CMD is one of "Add", "Remove".  Add is used to both add new or update existing.
* CONNECTION is a connection definition following the below format.

**CONNECTION Format**

    {"OutputDevice":DEVICE,"mode":0,PID=PIDNAME}

    {"OutputDevice":DEVICE,"mode":1,PID=PIDNAME}

    {"OutputDevice":DEVICE,"mode":2,"InputDevice"=DEVICE}

    {"OutputDevice":DEVICE,"mode":3,"Expression"=EXPRESSION}

* OutputDevice=output GPIO device name
* mode=connection type (ConnMode enum)
* PID=PID name (PID modes only)
* InputDevice=input GPIO device name (DevMode mode only)
* Expression=boolean expression (Custom mode only)

    enum ConnMode {
	PIDCooling=0,
	PIDHeating=1,
	DevMode=2,
	Custom=3,
    };

**PID Modes**

In PID modes (PIDCooling or PIDHeating), the connection is a 1:1 connection between a PID output (either heating or cooling side) to a GPIO.  


**DevMode Mode**

In DevMode, the connection is a 1:1 connection between a GPIO port (maybe an input or output) and a GPIO output.  Note that because there is a 2 second delay between output updates in the firmware event loop due to how long the OneWire sensors take to read, it may take a few seconds between one GPIO output going high and a linked GPIO output going high.

**Custom Mode**

In Custom mode the user supplies an expression to be evaluated.  The result of that expression is used to determine whether or not to set the output high or low.  This is the most powerful mode and was required to support turning on a glycol pump if any fermenter called for cooling.  Common boolean operators are supported - and (&), or (|), not (!), xor (^).  PID names are prepended with a square bracket '[' followed by a capital C or H to denote Cooling or Heating and the PID name.  GPIO devices are prepended with a curly brace '{' followed by the device name.

e.g.

    [CFermenter1 | [CFermenter2

The above expression will evaluate to true if the PID Fermenter1 or the PID Fermenter2 call for cooling.

**Example 'c' Command**

Command:

    c{"Connections":[{"Add":{"OutputDevice":"GlycolPump","mode":3,"Expression":"[CFermenter1 | [CFermenter2"}}]}

Reply:

    {"Connections":[{"OutputDevice":"GlycolPump","mode":3.00,"Expression":"[CFermenter1 | [CFermenter2"},{"OutputDevice":"GlycolFermenter2","mode":0.00,"PID":"Fermenter2"},{"OutputDevice":"GlycolFermenter1","mode":0.00,"PID":"Fermenter1"}]}