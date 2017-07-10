# Install Photon Firmware

1. Download the firmware images from the spark GitHub: https://github.com/spark/firmware/releases/tag/v0.6.2
2. Hook the BrewPi to your laptop and place in DFU mode (https://docs.particle.io/guide/getting-started/modes/photon/#dfu-mode-device-firmware-upgrade-)
3. Flash the base fireware using dfu-util

<pre>
   dfu-util -d 2b04:d006 -a 0 -s 0x8020000 -D system-part1-0.6.2-photon.bin
   dfu-util -d 2b04:d006 -a 0 -s 0x8060000:leave -D system-part2-0.6.2-photon.bin
</pre>

# Install BrewPi2 Application Firmware

1. Download the firmware image from the release page (https://github.com/etk29321/BrewPi2-firmware/releases)
2. Hook the BrewPi to your laptop and place in DFU mode (https://docs.particle.io/guide/getting-started/modes/photon/#dfu-mode-device-firmware-upgrade-)
3. Flash the application fireware using dfu-util

<pre>
    dfu-util -d 0x2B04:0xD006 -a 0 -s 0x80A0000:leave -D brewpi2.dfu
</pre>

# Configure WiFi

To configure wifi support, the BrewPi will need to be plugged in to a computer or RaspberryPi with the particle cli utility installed.  Particle cli is used to configure the wifi SSID, encryption, and passcode.

1. Plug BrewPi into computer
2. Put BrewPi in setup mode (depress setup button until it flashes blue)
2. Run particle setup wifi
3. Follow command line prompts to configure your local wifi settings
4. BrewPi will reboot.  Status light should begin blinking green
5. When connection is established, it will "breath" green (local wifi) or blue (particle cloud connected).

# Discover BrewPi2

The firmware supports multicast DNS service discovery (aka Bonjour).  Below are example commands on OS X to discover the IP and port of your BrewPi
<pre>
$ dns-sd -B  _brewpi._tcp .
Browsing for _brewpi._tcp
DATE: ---Thu 15 Jun 2017---
18:34:11.328  ...STARTING...
Timestamp     A/R    Flags  if Domain               Service Type         Instance Name
18:34:11.502  Add        2   4 local.               _brewpi._tcp.        1c0031001247343339383037
^C
$ dns-sd -q 1c0031001247343339383037.local
DATE: ---Thu 15 Jun 2017---
18:34:15.552  ...STARTING...
Timestamp     A/R Flags if Name                          Type  Class   Rdata
18:34:15.553  Add     2  4 1c0031001247343339383037.local.Addr   IN     192.168.8.147
^C
$ dns-sd -L 1c0031001247343339383037  _brewpi._tcp .
Lookup 1c0031001247343339383037._brewpi._tcp.local
DATE: ---Thu 15 Jun 2017---
18:34:26.543  ...STARTING...
18:34:26.544  1c0031001247343339383037._brewpi._tcp.local. can be reached at 1c0031001247343339383037.local.:8080 (interface 4)
</pre>

In the above example, the brewpi was discovered running on IP 192.168.8.147 and port 8080.

# Configure Networking (optional, but recommended)

1. Telnet to the BrewPi (e.g. 'telnet 192.168.8.147 8080' for the BrewPi discovered in the previous section).  This will connect you to the configuration interface.
2. Type in (or cut and paste) the configuration string to configure networking.  The string is a JSON string prepended with the command code 'i' as in the example below.  Successful configuration will echo back the JSON string.

<pre>      
telnet 192.168.8.147 8080
Trying 192.168.8.147...
Connected to 192.168.8.147.
Escape character is '^]'.
i{"useDHCP":0.00,"ipAddress":"192.168.8.147","netmask":"255.255.255.0","gateway":"192.168.8.1","dnsServer":"192.168.8.1","hostname":"1c0031001247343339383037","enableSyslog":1.00,"syslogServer":"192.168.8.20","syslogPort":514.00}
{"useDHCP":0.00,"ipAddress":"192.168.8.147","netmask":"255.255.255.0","gateway":"192.168.8.1","dnsServer":"192.168.8.1","hostname":"1c0031001247343339383037","enableSyslog":1.00,"syslogServer":"192.168.8.20","syslogPort":514.00}
</pre> 

3. Type 'w' and press return to store the configuration.  Note that you will need to power cycle the BrewPi currently for configuration to become active.

# Configure Devices, PIDs, and Connections

1. Telnet to your BrewPi and type 'd' and return to generate a list of all attached devices.  This will give you the OneWire addresses of everything.  You may wish to do this with only one device attached at a time so that you can label each one physically.
2. Once you've collected all the addresses, it's time to configure more meaningful names to each. This is done with the same 'd' command followed by a JSON string of updates to make.  Full documentation can be found on the protocol documentation page.  For this example, we'll just update the name.

<pre>
d{"Devices":[{"28a1da7f08000081":{"Name":"Fermenter1"}}]}
</pre>

3. Repeat the process until all devices are configured.
4. Type 'w' and press return to store the configuration.
5. Configure each PID.  PIDs are automatically build for each attached temperature probe.  A list of PIDs can also be retrieved using the 'p' command followed by return.  Set point for each PID can be set with the 's' command or the full PID configuration can be changed with the 'p' command followed by a JSON string.  Refer to the protocol documentation for the use of the 'p' command.  To set the set point, issue 's' followed by the PID name and set point.

<pre>
s{"Fermenter1":68}
</pre>

6. Type 'w' and press return to store the configuration.
7. Configure the connections.  Connections are the way that PIDs are tied to outputs.  Refer to the protocol documentation for a full explanation.  For this example, we'll connect the cooling output of our Fermenter1 PID to a GPIO called 'Fermenter1Glycol' that will actuate the glycol valve for Fermenter1.

<pre>
c{"Connections":[{"Add":{"OutputDevice":"Fermenter1Glycol","mode":0,"PID":"Fermenter1"}}]}
</pre>

8. Type 'w' and press return to store the configuration.