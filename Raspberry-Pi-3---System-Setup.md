Welcome to the RasPi3-WebServer wiki!

Here is how to setup your Raspberry Pi-3:
```
1. Download Raspbian Stretch
2. sudo raspi-config (Requires keyboard and mouse)
   2a. Configure as follows:
      a. #1 - Change password
      b. #2 - Change hostname (I have 9 nodes numbered 0 - 9 so I used NodeX)
      c. #3 - Boot Options
         B1 Desktop / CLI: CLI
         B2 Wait for Network: YES
         B3 Spash screen: No
      d. #4 - Localisation Options
         I1 Change Locale: uncheck en_GB, check en_US.UTF-8 UTF-8
            Select en_US.UTF-8
         I2 Change Timezone: Choose America
            Select New York (or whatever your timezone is)
         I3 Change Keyboard Layout: Choose Generic 101-key PC
            Choose: Other then choose English (US)
               The default
               No compose key
               No
         I4 Change Wi-Fi Country: Choose US
      e. #5 - Interface Options
         P2 SSH: Yes
      f. #7 - Advanced Options
         A1 Expand Filesystem
         A3 Memory Split: 16
         A7 Network Interface Names: YES
      g. #8 - Update
3. sudo reboot -now
4. ifconfig - get the network name (I.E. enxb827ebd05197)
5. sudo nano /etc/dhcpcd.conf
   5a. Uncomment the lines:
      interface eth0 (change to the network name you grabbed earlier)
      static ip_address (change to the static IP you would like)
      static routers
      static domain_name_servers (make sure the gateway and google dns is in here 8.8.8.8)
6. sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
   6a. Remove any WIFI interface
7. On Head Computer (Manager) - ssh <IP ADDRESS>
   7a. Type yes then CTRL-C
8. On Head Computer (Manager) - ssh-keygen
9. On Head Computer (Manager) - ssh-copy-id -i ~/.ssh/<NAME OF KEYGEN> pi@<IP ADDRESS>
```