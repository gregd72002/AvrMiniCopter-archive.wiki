* "What are the goals of this project?":#goals
* "Why does AvrMiniCopter boot two times?":#twoboots
<b><a name="goals">Q:</a> Why does AvrMiniCopter boot two times?</b>
AvrMiniCopter will boot twice only on the very first boot. This is to setup and tweak the operating system.

### What is the password?
SSH password: rpicopter
Ad-hoc WEP password: 01234
AP WPA password: 01234567

### How do I connect over bluetooth
AvrMiniCopter implements Bluetooth PAN networking. 
For security reasons you will need to enter your client device MAC address into /etc/wireless/pin
Reboot and retry.

### How do I connect over Wifi
By default AvrMiniCopter creates a Ad-Hoc hotspot. You can connect to it using your wireless device.
Please note that Android devices do not fully support Ad-hoc networking and as such you might need to use a different device.

### What is AvrMiniCopter IP address
WIFI network IP: 10.0.2.1
If you are using bluetooth the IP is: 10.0.1.1

### How do I change WIFI settings?
If you have network connection to AvrMiniCopter, open you internet browser and navigate to the IP address of AvrMiniCopter. Choose "Wifi Settings".

Edit "wifi.sh", lines 76-78:
For Ad-hoc - uncomment createAdHocNetwork
For AP network - uncomment createAPNetwork
createSoftAPNetwork is an experimental option for devices that do not support AP network, most likely will not work

You can also connect AvrMiniCopter to your existing Access Point. To do so:
1) edit "wifi.sh" line 5 and enter your AP name
2) edit "wpa_supplicant.conf" to reflect your network security