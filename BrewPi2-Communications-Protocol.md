# BrewPi2 Communications Protocol

The BrewPi2 communications protocol is a text based protocol.  Valid request commands contain a single character command identifier followed by an optional JSON payload.  Valid request replies are JSON.

e.g. Setting the PID attached to temperature sensor Fermenter1 to 68 degrees. 

Command:

    s{"Fermenter1":68}

Reply:

    {"PIDs":[{"Sensor":"Fermenter1","Kp":5.00,"Ki":0.25,"Kd":-1.50,"setPoint":68.00,"temp":78.35,"PID":693.51,"state":2.00,"heating":1.00,"cooling":0.00,"deadBand":0.00,"PWMScale":1.00,"PWMDutyCycle":255.00},{"Sensor":"Fermenter2","Kp":5.00,"Ki":0.25,"Kd":-1.50,"setPoint":80.00,"temp":78.35,"PID":822.87,"state":2.00,"heating":1.00,"cooling":0.00,"deadBand":0.00,"PWMScale":1.00,"PWMDutyCycle":255.00}]}

## Command Summary
 
* i - Get or set network configuration
* d - Perform device search, returns known devices.  Update device attributes
* p - List or update PIDs
* c - List or update Connections
* l - Current status of all temperature sensors and GPIO ports
* s - Set PID set point
* t - Toggle GPIO output 
* w - Write config to EEPROM
* r - Read config from EEPROM
* e - Dump EEPROM contents to serial console and syslog
* ec - Erase EEPROM contents (write all 0xFF's)

## Command Detail

### i -Get or set network configuration

With no payload, the i command will return the current in-memory network configuration.  _(Note that this is the in memory configuration, not the active IP or what is stored in EEPROM.  In most cases they will be the same, but not if the configuration has been changed but the BrewPi has not been rebooted or config written to EEPROM.)_

**Example Reply**
<pre>      {"useDHCP":0.00,"ipAddress":"192.168.8.147","netmask":"255.255.255.0","gateway":"192.168.8.1","dnsServer":"192.168.8.1","hostname":"1c0031001247343339383037","enableSyslog":1.00,"syslogServer":"192.168.8.20","syslogPort":514.00}
</pre>

**Format**
_Note that it is expected that all parameters are given when setting the network configuration._
     i{"useDHCP":DHCP,"ipAddress":IPADDRESS,"netmask":NETMASK,"gateway":GATEWAY_IP,"dnsServer":DNS_SERVER_IP,"ntpserver":NTP_SERVER_NAME","hostname":HOSTNAME,"enableSyslog":SYSLOG,"syslogServer":SYSLOG_SERVER_IP,"syslogPort":SYSLOG_PORT}

Where

* DHCP is a 1 or 0 indicating if the BrewPi should use DHCP or static IP address
* IPADDRESS is the static IP address to use if DHCP is set to 0
* NETMASK is the network mask to use if DHCP is set to 0
* GATEWAY_IP is the IP address of the network gateway router if DHCP is set to 0
* DNS_SERVER_IP is the IP address of the DNS server to use if DHCP is set to 0
* NTP_SERVER_NAME is the name of the NTP server to use to set the system time (default is pool.ntp.org)
* HOSTNAME of the BrewPi.  This will be used as the mDNS hostname and in all syslog messages.  Default is 'brewpi'.
* SYSLOG is a 1 or 0 indicating if the BrewPi should log messages to a syslog server
* SYSLOG_SERVER_IP is the IP address of the syslog server that BrewPi will use if SYSLOG is set to 1
* SYSLOG_PORT is the UDP port that the syslog server is listening on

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