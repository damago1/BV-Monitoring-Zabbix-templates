# BV-Monitoring-Zabbix-templates
Templates for environmental monitoring hardware manufactured by BV Grupa (bvmonitoring.pl). 
They include monitoring of temperature, humidity, voltage, smoke detection, fire detection, relays etc. 

BV Monitoring is a series of hardware devices dedicated for Zabbix system which extend cababilities of Zabbix into environmental monitoring. 
In server rooms it can monitor temperature, humidity, condensation, water on the floor, smoke detection, people's presence detection, tampering derection - cabinet open signal, 
also energy (voltage presence and quality)
In industry it can monitor all range of parameters like liquid levels, gas levels, 
All data is collected by industry standard and open source Zabbix system. 

Installation: 
- consult the version of your BV Monitoring devices: 
  login to the web gui of the device, in the top left corner of the main screen you will see "App Version: xx.xx" which indicates which is the correct version of your device
  please note that except for version 1.0 the versions >1.5 usually are cross compatible

- download the correct template version (v1.0, v1.5, v1.6 etc.) json file to a folder on your computer or git-clone the repository

- open zabbix gui in browser. navigate to "data collection -> templates" and there is an "IMPORT" button in the to right corner of the screen. 

- import the template

Connecting to device:
- create new host in Zabbix
- fill in the dns name or ip address of the device. no need to specify port number. 
- attach imported template
- save the newly created host
- wait for sensors autodiscovery

Customization:
- the device name and installation place should be imported automatically during autodiscovery
- sensor names should be inported automatically during autodiscovery
- for digital sensors you can add more information on value mapping (for instance value '1' = people present, '0' = nobody here, etc.)
- for analog sensors you can add values preprocessing (to map values from -1000 to 1000 obtained by sensors into meaningfull values and correct dimensions (hPa, Volt, Ampere, PSI, degrees, etc.))

Version information:
- initial release 

Author: 
- Marcin Gosiewski
