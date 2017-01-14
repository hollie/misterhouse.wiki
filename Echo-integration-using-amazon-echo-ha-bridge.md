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

    mkdir /volume1/@appstore/Amazon_Echo_HA_Bridge/
    cd /volume1/@appstore/Amazon_Echo_HA_Bridge/
    curl -L https://github.com/armzilla/amazon-echo-ha-bridge/releases/download/v0.2.1/amazon-echo-bridge-0.2.1.jar >amazon-echo-bridge-0.2.1.jar
    vi listen.sh

insert this

    #!/bin/sh
    SYNOIP=$(ifconfig eth0|grep -oP "inet addr:\K[0-9.]+")
    BASEPATH=$(dirname $0)
    LOGPATH=$BASEPATH/log
    mkdir -p $LOGPATH
    LOGFILE="$LOGPATH/amazon_bridge.log"
    JARFILE="amazon-echo-bridge.jar"
    JAVA="/volume1/@appstore/Java8/j2sdk-image/bin/java"
    if [ -f $JARFILE ]; then
        CMD="nohup $JAVA -jar amazon-echo-bridge.jar --upnp.config.address=$SYNOIP"
        echo "Executing: $CMD"
        $CMD >> $LOGFILE &
    else
        echo "Amazon Echo JAR file not found. Download from https://github.com/armzilla/amazon-echo-ha-bridge/releases"
        echo "Rename or link it to '$JARFILE'"
    fi

(to override default HTTP port 8080, add --server.port=yyyy after the jar)

    chmod +x listen.sh
    sh listen.sh

logs are in /volume1/@appstore/Amazon_Echo_HA_Bridge/log/amazon_bridge.log
Be patient - start takes quite a while.

add/remove devices:
http://synology:8080/configurator.html

-----------
Bridge server:   update the address with your server IP i.e.:  http://synology:8080/api/devices


Add a new device

Name:  ie: Kitchen

On URL:     http://synology:8080/ia5/set?$kitchen_light=on
Off URL:     http://synology:8080/ia5/set?$kitchen_light=off

---------

go to echo settings
http://echo.amazon.com/#settings/connected-home
and have her Discover Devices

or simply say

"Alexa discover devices"

---------------------------------------------------------------------------------------

Now you should be able to control your devices as follows:

"Alexa turn on/off \<name>"

"Alexa turn on my kitchen light"