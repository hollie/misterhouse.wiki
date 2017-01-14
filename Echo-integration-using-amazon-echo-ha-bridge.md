the updated version now a nicer UI for editing existing devices.

All versions can be found here:   https://github.com/armzilla/amazon-echo-ha-bridge/releases

I found the following bridge which allows the echo to control pretty much any device.

It works with the on off commands..

ie:
Alexa turn on my kitchen lights
Alexa turn off my kitchen lights

She simply responds with "OK" and since it's handled locally, it is fast.  In most cases, my lights are on/off before she finishes saying OK


You need to include the URL for the on/off commands.. the URL could be a Perl script to kick off more than a simple lights on/off command


https://github.com/armzilla/amazon-echo-ha-bridge

the requires Java 8

here's a description from the github page:

-----------
emulates philips hue api to other home automation gateways. The Amazon echo now supports wemo and philip hue... great news if you own any of those devices! My house is pretty heavily invested in the z-wave using the Vera as the gateway and thought it would be nice bridge the Amazon Echo to it.

Register a device, bind to some sort of on/off (vera style) url
-----------






Here are the steps I used to install the bridge on my Synology

------------------------------------------------------------------------

Amazon Echo HA Bridge install on Synology  (it can be run on pretty much anything.. include Pi's)

mkdir
/volume1/@appstore/Amazon_Echo_HA_Bridge/

cd
/volume1/@appstore/Amazon_Echo_HA_Bridge/

curl -L https://github.com/armzilla/amazon-echo-ha-bridge/releases/download/v0.2.1/amazon-echo-bridge-0.2.1.jar >amazon-echo-bridge-0.2.1.jar
(if a direct curl doesn't work, download from the link and transfer to your location)

vi listen.sh

nohup java -jar amazon-echo-bridge-0.2.1.jar  --upnp.config.address=<synology IP> >> /volume1/@appstore/Amazon_Echo_HA_Bridge/log/amazon_bridge.log &

(to specify port, add --server.port=yyyy  ie:   java -jar amazon-echo-bridge-0.1.3.jar --upnp.config.address=<synology IP> --server.port=yyyy)

chmod +x listen.sh

sh listen.sh

logs are in
/volume1/@appstore/Amazon_Echo_HA_Bridge/log/amazon_bridge.log


add/remove devices:
http://<synology IP>:8080/configurator.html

-----------
Bridge server:   update the address with your server IP.. i.e.:  http://<synology IP>:8080/api/devices


Add a new device

Name:  ie: Kitchen

On URL:     http://<Misterhouse IP>/ia5/set?$kitchen_light=on
Off URL:     http://<Misterhouse IP>/ia5/set?$kitchen_light=off


---------

go to echo settings
http://echo.amazon.com/#settings/connected-home
and have her Discover Devices

or simply say

"Alexa discover devices"

---------------------------------------------------------------------------------------

Now you should be able to control your devices as follows:

Alexa turn on/off <name>

Alexa turn on my kitchen light