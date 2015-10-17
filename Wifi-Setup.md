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
      IP:192.168.8.147 MAC: 6c:b:84:59:9e:b9</pre>

8. In your home router, configure a static DHCP lease for the MAC address returned in step 7.  This is now your static IP for your BrewPi
9. Reboot your BrewPi to bring it up on its new static IP.