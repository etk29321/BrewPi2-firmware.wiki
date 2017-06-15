#Wifi Setup

To configure wifi support, the BrewPi will need to be plugged in to a computer or RaspberryPi with the particle cli utility installed.  Particle cli is used to configure the wifi SSID, encryption, and passcode.

1. Plug BrewPi into computer
2. Put BrewPi in setup mode (depress setup button until it flashes blue)
2. Run particle setup wifi
3. Follow command line prompts to configure your local wifi settings
4. BrewPi will reboot.  Status light should begin blinking green
5. When connection is established, it will "breath" green (local wifi) or blue (particle cloud connected).
6. Open up serial terminal to the BrewPi (e.g. screen dev/cu.usbmodem1)
7. Type 'i'.  This is the get IP info command.  The BrewPi will respond with the device's assigned IP address and MAC address.

      <pre>prompt$ telnet 192.168.8.147 8080
      Trying 192.168.8.147...
      Connected to 192.168.8.147.
      Escape character is '^]'.
      i
         {"useDHCP":0.00,"ipAddress":"192.168.8.147","netmask":"255.255.255.0","gateway":"192.168.8.1","dnsServer":"192.168.8.1","hostname":"1c0031001247343339383037","enableSyslog":1.00,"syslogServer":"192.168.8.20","syslogPort":514.00}

</pre>

8. In your home router, configure a static DHCP lease for the MAC address returned in step 7.  This is now your static IP for your BrewPi
9. Reboot your BrewPi to bring it up on its new static IP.


#mDNS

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