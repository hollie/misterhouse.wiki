# Introduction
[Tasmota](https://tasmota.github.io/docs/) is custom firmware that is available for ESP8266 based devices allowing for web, timer, OTA firmware updates and sensor support. Tasmota allows for ESP8266 based devices such as the Sonoff family or dev boards like the Wemos D1 mini to be controlled via HTTP, MQTT and KNX allowing for integration into just about any home automation ecosystem available.

This page describes how to use Misterhouse with Tasmota devices via both HTML and MQTT. Please be patient as it is currently a work-in-progress

# Installation and Configuration
## HTML Method


## MQTT method
### MQTT Installation
First you will need to install an MQTT Broker and note down its IP address and port. These instructions were tested with Mosquitto on a raspberry PI.
### Configuration
Next you need to add the following to your mh.ini file;
```
# mandatory parameters for MQTT
mqtt_host=192.168.100.64
mqtt_server_port=1883
mqtt_topic=stat/#
mqtt_debug=0

#optional parameters for MQTT
mqtt_LWT_topic=tele/Misterhouse/LWT
mqtt_LWT_payload=offine
mqtt_user=user 
mqtt_password=password 
mqtt_keepalive=120 
```
Next make sure your lib/read_table_A.pl contains the following;
```
#-------------- MQTT Objects -----------------
    
	elsif ( $type eq "MQTT_GATEWAY" ) {
 		# there must be one record for the gateway above any MQTT_DEVICE definitions
		# it takes the following format
		# MQTT_GATEWAY, name_of_gateway
		# e.g.MQTT_GATEWAY, mqtt_1
		require 'mqtt.pm';
		( $name ) = @item_info;
		$code .= sprintf( "\n\$%-35s = new mqtt(\"%s\", \$config_parms{mqtt_host},
				\$config_parms{mqtt_server_port},
				\$config_parms{mqtt_topic},
				\$config_parms{mqtt_username}, 
				\$config_parms{mqtt_password}, 121);\n",
			$name,
			$name
		);
	}

	elsif ( $type eq "MQTT_DEVICE" ) {
        # there is one record per mqtt device and it must be below the MQTT_GATEWAY definition
        # it takes the following form
		# MQTT_DEVICE, name_of_device, groups, name_of_gateway, topic
		# e.g. MQTT_DEVICE, MQTT_test, Kitchen, mqtt_1, stat/mh_mqtt_test/SENSOR 
		# if the device is to transmit to MH, its topic must match the 
		# config parameter mqtt_topic in the mh.ini file	
		require 'mqtt.pm';
		my ($MQTT_gateway_name, $MQTT_topic);
		( $name, $grouplist, $MQTT_gateway_name, $MQTT_topic ) = @item_info;
		
		$code .= sprintf( "\n\$%-35s = new mqtt_Item(\$%s\,\"%s\");\n",
			$name, $MQTT_gateway_name, $MQTT_topic );
		
	}

#-------------- End MQTT Objects ----------------
```

Then you can add MQTT items to your items.mht file as in the example below;
```
# MQTT_GATEWAY, name_of_gateway
MQTT_GATEWAY, mqtt_1
# MQTT_DEVICE, name_of_device, groups, name_of_gateway, topic
MQTT_DEVICE, MQTT_test, Kitchen, mqtt_1, cmnd/mh_mqtt_test/POWER 
```
Set up your Tasmota device and in its web interface add the mqtt broker ip address and the Topic (mh_mqtt_test in this example)
You should now be able to control the device by any of the normal Misterhouses interfaces.

# More advanced implementation notes


# Useful MQTT utilities
The Tasmota web Console is extremely useful for finding out whats going on with a device, simply point your browser at `http://device_ip_addres/cs`.
The following tools are also handy;

| Activity  | Tool |
| ------------- | ------------- |
| Flashing devices via USB/FTDI  | [Tazmotizer](https://github.com/tasmota/tasmotizer) |
| Managing multiple tasmota devices  | [TDM](https://github.com/jziolkowski/tdm)  |
| Monitoring MQTT traffic | [MQTT.fx](https://mqttfx.jensd.de/) |

# Acknowledgements
Thanks to 
Neil Cherry for creating the Misterhouse MQTT interface
Jeff Siddall for his work on the HTML interface
Theo Arends for starting the Tasmota project
Andy Stanford-Clark and Arlen Nipper for creating MQTT

