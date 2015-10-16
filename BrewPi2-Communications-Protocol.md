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

## Command Detail

### i -Get IP and MAC addresses

