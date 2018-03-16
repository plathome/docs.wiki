# Quick Start
## Requirements
* Web browser  
Google Chrome or Firefox  
* serial connection application  
* ssh client  


## Preparation
connect AC adapter and power on automatically  

### Connection with Wireless network  
1. Connect with the following information  
SSID : iotfamily_***SERIAL_NUMBER***  
Password : openblocks  

    ***SERIAL_NUMBER*** is on back of the body.

1. Access with browser  
    HTTPS : https://192.168.254.254:4430  
    HTTP : http://192.168.254.254:880  

### Connection with wired network  
1. Connect with ethernet cable  

1. Setting IP address to client as following  
192.168.253.0/24  

1. Access with browser  
    HTTPS : https://192.168.253.254:4430  
    HTTP : http://192.168.253.254:880  


## Initial Settings

1. License Agreement  
Scroll to the end of screen and read contents.  
If you accept license, select [Agree].  

1. Web UI Administrator Account Settings  
Input username and password and click [Save].  

1. Network Settings  
Set Wireless LAN and/or Ethernet you use.  
    1. Wireless LAN  

    1. Ethernet  

    1. enable ssh connection  
If you use ssh connection, you need to enable ssh connection.  
[System] -> [Filter] tab  
enable ssh

1. Reboot  
Reboot for applying settings.  


## Login  
### Login information  
Login : root  
Password : 0BSI0T 

### serial port connection  
1. Connect with USB console cable  

1. Setting serial connection as following  
Baud rate : 115200bps  
Data length : 8bits  
Parity : None  
Stop : 1bit  

### ssh connection  
1. connect with ssh client  
In case you set DHCP at IP address setting, you need to confirm IP address with serial port connection before ssh connection.  


## Next Step

* [How to get BLE beacon data](https://github.com/plathome/docs/wiki/How-to-get-BLE-beacon-data)
* Hands-on to create custom handler

## Reference

