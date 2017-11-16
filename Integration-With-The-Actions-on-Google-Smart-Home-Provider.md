# Introduction
  
"Actions on Google" (AoG) is a program that allows for the development of
actions/applications that interact with the Google Assistant, which is the
"brain" that powers smart speakers like the Google Home, as well as smart
phones. For more details visit the Actions on Google homepage at
[https://developers.google.com/actions/](https://developers.google.com/actions/).

Actions on Google has a "Smart Home" component that allows anyone to integrate
a "Smart Home" solution (like Mister House) with the Google Assistant. This
component is called the "Actions on Google Smart Home Provider", and its
documentation is available at https://developers.google.com/actions/smarthome/.

The Actions on Google Smart Home Provider relies on Google's Home Graph, which,
according to https://developers.google.com/actions/smarthome/, is a
"database that stores and provides contextual data about the home and its
devices".

This page documents how Mister House can be integrated with the Google
Assistant by using the Actions on Google Smart Home Provider.

# High Level Overview

The following figure shows how things work once Mister House has been
integrated with the Google Assistant via the Actions on Google Smart Home
Provider:

![Mister House AoG Traffic Flow](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/MisterHouse-AoG.png)

The above picture shows the steps involved when a user asks the Google
Assistant to turn on a light. The steps are as follows:

1. The user asks the Google Assistant, running on a smart speaker like the
Google Home, or on a smart phone, to turn on the light.

2. Because the Google Assistant has been previously integrated with Mister
House via the Actions on Google Smart Home Provider, turning on light is a
"built-in" action, which means that the device on which the Google Assistant is
running does not need to "talk" to an external entity to be told how to handle
the action. Instead, it handles the request by forwarding it to Google's Home
Graph.

3. Home Graph, which knows about devices in the Smart Home, sends a command to
turn on the specific light to a "fulfillment" URL that was specified during the
setup process. In the above example, that URL is https://203.0.113.10/mrhouse.

4. The request from Home Graph reaches the Internet firewall at the Smart Home.
The Internet firewall is configured to forward all HTTPS (TCP/443) requests to
an internal (on the private network) reverse proxy.

5. The reverse proxy at 192.168.1.10 receives the requests and reverse-proxies
it to 192.168.1.123:8080. 192.168.1.123 is the machine where Mister House is
running, and 8080 is the TCP port on which the Mister House HTTP server is
listening.

6. Mister House finally receives the request and turns on the right light.

It is important to note a few points about this process:

1. There is always a request that comes from the "cloud" to finally activate
(turn on or off) the light. The exchange is authorized, authenticated, and
secure (encrypted over SSL/TLS), but if you have concerns with this arrangement
then this solution is not for you. Instead, look at integration via Mister
House's native HUE emulation as a possible alternative.

2. Mister House does not support HTTPS, only HTTP, and Actions on Google
fulfillment requests must take place over HTTPS. This makes it necessary to
introduce a reverse proxy, like the Apache HTTP server, so the fulfillment
request sent over HTTPS can be reverse-proxied to the port on which Mister
House's HTTP server is listening (TCP/8080 in the above example).

There a couple of ways to set up the proxing mechanism. One involves the use of
local reverse-proxy (the case depicted in the figure above), and the other
involves the use of ngrok (see ngrok.com). In either case, if you are not
comfortable setting up a proxing mechanism then this solution is not for you
and you may have better luck with the native HUE emulation.

3. This solution requires creating a developer project at the Actions on Google
Developer Console and using the Actions SDK. It also requires using your
developer project in "test mode" because it is unlikely that Google will
approve your project/application if you submit it for approval (nor would you
want to see your integration with Mister House as a Google Assistant
action that anyone can run). None of this is a complicated process, but
it does require some configuration and effort on your part.

# Setting Things Up -- Your Developer Project

Start at the following page for instructions on how to create your developer project:

https://developers.google.com/actions/smarthome/create-app#create_a_developer_project_and_action_package

The following document, linked to from the previous page, also has good information on how to create your project:

https://developers.google.com/actions/sdk/create-a-project 

An important piece of information that you need to provide is the "fulfillment"
URL, which in the page linked to above is
"https://example.com/google-assistant/endpoint". You need to think about how
you will handle the fulfillment request that will come from Google's Home Graph
via HTTPS so it ends up being handled by the Mister House HTTP server. This
involves port forwarding on your Internet firewall or router and the use of a
local reverse proxy like Apache, or the use of ngrok.

The fulfillment URL is provided as part of the "action package", which is just a file in JSON format, and that is documented at first link above. The action package is later sent to the Google cloud when the command `gactions update --action_package PACKAGE_NAME --project PROJECT_NAME` is executed.

What follows is a few screenshots of how a sample project looks like at https://console.actions.google.com/.

First, the **project overview** page:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/overview.png)

Make sure you visit each category. Some pieces of information are optional. The web application will tell you if you have not provided some mandatory information and you try to move away.

Next, the **Overview -> App information -> Details:** page:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/overview-appinfo-details.png)

The **Overview -> App information -> Images:** page:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/overview-appinfo-images.png)

The **Overview -> App information -> Additional Information:** page:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/overview-appinfo-additional-information.png)

The page that you get at **Overview -> "Account linking (optional)"** is very important, and regardless of what the name "optional" in the link says, there is nothing optional about it (it is required to be able to use the Actions on Google Smart Home Provider) -- there you configure the "grant type", which for the MisterHouse integration is "Implicit", the client ID (something you make up), and the authorization URL for account linkin (which MisterHouse will handle). The "Account linking" page looks like this:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/overview-account-linking.png)

Clicking on the gear icon on the top left (right next to "Overview") will take you to this page:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/project-settings.png)

# Setting Things Up -- Account Linking

After you have created your developer project you need to configure account
linking -- when you set up the integration of Mister House with the Google
Assistant you need to authenticate, and after you authenticate, Mister House
generates an "access token" that is sent by Home Graph in every request. Mister
House checks this access token and only accepts requests that have a valid
access token.

Account linking for the Mister House integration with the Google Assistant uses
Open Authentication (OAuth) implicit flow.  To set up account linking using
OAuth implicit flow follow the instructions at the following page:

https://developers.google.com/actions/identity/account-linking#enabling_account_linking

You do not need to know the details of how OAuth with implicit flow works, but
if you are interested in knowing the details, the details are the following
location:

https://developers.google.com/actions/identity/oauth2-implicit-flow

A screenshot of the **Account Linking** is shown in the previous section.

# Setting Things Up -- Mister House

You must tell Mister House what objects you want to expose to the Google
Assistant. To do this you can add the devices via a .mht file, or via user
code.

For example, using a .mht file you can do the following:

```
Format = A

#
# Actions on Google MisterHouse items.
#

#
# AOGSMARTHOME_ITEMS, <object name>
#
AOGSMARTHOME_ITEMS, AoGSmartHomeItems

#
# AOGSMARTHOME_ITEM, <object name>, <arg1>, <arg2>, <arg3>, <arg4>, <arg5>, <arg6>
#
# <arg1>: Real (MisterHouse) object name
# <arg2>: Friendly name
# <arg3>: Subroutine used to change the object state
# <arg4>: State mapped to AoG Smart Home ON command
# <arg5>: State mapped to AoG Smart Home OFF command
# <arg6>: Subroutine used to get the object state
# <arg7>: AoG Smart Home device properties
#
# AoG Smart Home device properties (arg7) is a colon-separated list of
# properties that will be sent to the AoG Smart Home Provider in the
# response to the SYNC request. For example:
#
# type=switch:room=Dining Room
#
# Currently only the 'type' and 'room' properties are supported.
#
# 'type' can be 'light', 'switch', and 'scene'. These values align with the
# same device types documented at:
#
# https://developers.google.com/actions/smarthome/guides/
#

AOGSMARTHOME_ITEM, AoGSmartHomeItems, appliance_linc, Appliance Linc, &set_if_needed, , , , type=Switch
AOGSMARTHOME_ITEM, AoGSmartHomeItems, outdoor_module, Outdoor Switch, &set_if_needed, , , , type=Switch
AOGSMARTHOME_ITEM, AoGSmartHomeItems, driveway_light, Driveway Light, &set_if_needed, , , , type=Light:room=Driveway
AOGSMARTHOME_ITEM, AoGSmartHomeItems, garage_hallway_light, Garage Hallway Light, &set_if_needed, , , , room=Garage Hallway
AOGSMARTHOME_ITEM, AoGSmartHomeItems, garage_light, Garage Light, &set_if_needed, , , , room=Garage
AOGSMARTHOME_ITEM, AoGSmartHomeItems, dining_room_light, Dining Room Light, &set_if_needed, , , , room=Dining Room
AOGSMARTHOME_ITEM, AoGSmartHomeItems, master_closet_light, Master Closet Light, &set_if_needed, , , , room=Master Closet
AOGSMARTHOME_ITEM, AoGSmartHomeItems, family_room_light, Family Room Light, &set_if_needed, , , , room=Family Room
AOGSMARTHOME_ITEM, AoGSmartHomeItems, foyer_light, Foyer Light, &set_if_needed, , , , room=Foyer
AOGSMARTHOME_ITEM, AoGSmartHomeItems, breakfast_light, Breakfast Light, &set_if_needed, , , , room=Breakfast
AOGSMARTHOME_ITEM, AoGSmartHomeItems, upstairs_hallway_light, Upstairs Hallway Light, &set_if_needed, , , , room=Upstairs Hallway
AOGSMARTHOME_ITEM, AoGSmartHomeItems, kitchen_light, Kitchen Light, &set_if_needed, , , , room=Kitchen
AOGSMARTHOME_ITEM, AoGSmartHomeItems, playroom_light, Playroom Light, &set_if_needed, , , , room=Playroom
AOGSMARTHOME_ITEM, AoGSmartHomeItems, front_porch_fan, Front Porch Fan, &set_if_needed, , , , type=Switch:room=Outside
AOGSMARTHOME_ITEM, AoGSmartHomeItems, front_porch_light, Front Porch Light, &set_if_needed, , , , room=Outside
AOGSMARTHOME_ITEM, AoGSmartHomeItems, kitchen_mode, Kitchen Mode, voice-cmd: everybody is in the kitchen, , , , type=Scene
AOGSMARTHOME_ITEM, AoGSmartHomeItems, christmas_lights, Christmas Lights
```

# Putting It All Together

Follow the instructions at the following page to deploy and start testing your
project:

https://developers.google.com/actions/smarthome/testing-deploying

The actual command that you need to run to deploy (in test mode) your project to devices (Google Home smart speakers, smartphones) linked to your Google developer account will be something like this:

'''
shell$ gactions test --action_package action.json --project misterhouse-bridge
'''

"action.json" is a file that has this content:

'''
{
    "actions": [{
        "name": "actions.devices",
        "deviceControl": {
        },
        "fulfillment": {
          "conversationName": "automation"
        }
    }],
    "conversations": {
        "automation": {
            "name": "automation",
            "url": "https://www.example.com/mh"
        }
    }
}
'''

"https://www.example.com/mh" is the "fulfillment URL" -- the Google cloud will make an HTTP POST over HTTPS to tell MisterHouse what to do, i.e. one of three things: "sync" (get a list of devices), "query" (ask for the state of a device), or "execute" (set the state of a device).

"misterhouse-bridge" is the project ID. You get that from the "Settings"
screen (see screenshots in the previous section).

Note that you will not be deploying your project for everybody to
see as that requires submitting your project/application for formal
review and approval. Instead, you will be "testing" your project, which
actually deploys the application for "private" use on your devices
(smart speakers and phones).

At this point you can do some testing using the Actions on Google Simulator -- you get to it from https://console.actions.google.com/ -- it will be in the menu on the left, under "Simulator". Here is a screenshot:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/simulator.png)

# Letting Your Google Assistant Know About Your Devices

After your project has been deployed in testing mode, and after you have configured MisterHouse to interact with the Google Assistant via the Actions on Google Smart Home Provider you need to tell the Google Assistant about your devices. This is done either from the Google Home app on a smartphone or tablet, or from the "Settings" pages of the Google app (also on a smartphone or tablet). The general steps, using a recent version of the Google app, are:

1. Open the Google app
1. Tap on the "hamburger" menu at the bottom (varies by version)
1. Select "Settings"
1. In the "Google Assistant" section, tap on "Settings"
1. Scroll down and tap on "Home control"
1. Click on the blue circle with a plus ('+') sign
1. You will see a list of services that you can choose from. If you set up your project correctly, and deployed it with the "gactions test" command mentioned above, you should see your project in that list of services -- it will be something like "[test] Mister House" (the name of the project is something you control via the "App information" page of the project; see above).
1. Tap on your project name -- that will kick off the account linking, i.e. your MisterHouse account will get linked to Google's HomeGraph and an access token will be generated. All this is handled by MisterHouse. You will be redirected to a MisterHouse-generated page where you have to enter your MisterHouse credentials.
1. If everything goes well all the devices you have exposed to MisterHouse via AOGSMARTHOME_ITEMS as described above will show up in the app. After this point you will be able to control MisterHouse items via the Google Assistant. See this link for some examples: https://support.google.com/assistant/answer/7314909?hl=en

You can use your voice (smartphone or on smart speaker like the Google Home) to send commands. A nice additional benefit is that you can send commands by typing on the on-screen keyboard of your smartphone or tablet; here's a screenshot:

![Project Overview](https://raw.githubusercontent.com/wiki/hollie/misterhouse/images/AoG/assistant-keyboard.png)

# Final Notes

The Actions on Google Smart Home Provider is in its very early stages -- Google is still in the process of developing this "API" and adding new device types and device traits to it.

The list of supported device types is available at:

https://developers.google.com/actions/smarthome/guides/

And the list of supported device traits is available at:

https://developers.google.com/actions/smarthome/traits/

You will notice that there are no device types to represent common things like doors and blinds; hopefully they will be added soon.

The integration of MisterHouse with the Actions on Google Smart Home Provider is also in its very early stages. Some additional work will be needed to expose more MisterHouse items to the Actions on Google Smart Home Provider.

