Misterhouse now natively supports Philips Hue emulation, so in theory any thing that supports the Hue is supported by the Misterhouse Hue emulation module. 

Currently the only things that have been tested is Google Home and Amazon Echo.

# mh.private.ini Configuration

Note: You must use port 80 for Google Home, it is locked down to port 80. The user running MH must be root to run on port 80 or you have to give the MH user rights to use the port.

# For Google Home and a reverse proxy (Apache/IIS/etc):

    alexa_enable = 1
    alexaHttpPortCount = 0   # disables all proxy ports
    alexaHttpPort = 80       # tells the module to send port 80 in the SSDP response and look for port 80 in the HTTP host header
    alexaObjectsPerGet = 300 # Google Home can handle us returning all objects in a single response

Notes: 
 Your reverse proxy must be listening on port 80. 
 In the Apache proxy make sure you send any of the requests below to MH unauthenticated:
  /discovery.xml
  /api*
 Being that there is no authentication, you can allow only the the Google Home IP to the directories above.

# For Google Home by changing the MH web port (preferred method for Google Home):

    alexa_enable = 1
    http_port = 80   # Set the Misterhouse web port to 80
    alexaObjectsPerGet = 300 # Google Home can handle us returning all objects in a single response

# For Google Home using the builtin proxy port:

    alexa_enable = 1
    alexaHttpPortCount = 1   # Open 1 proxy port on port 80 (We default to port 80 so no need to define it)
    alexaNoDefaultHttp = 1   # Disable responding on the default MH web port because Google Home will not use it any way.
    alexaObjectsPerGet = 300 # Google Home can handle us returning all objects in a single response

# For Echo (Chunked method):

    alexa_enable = 1
    alexaEnableChunked = 1


# MHT configuration 

    ALEXA_BRIDGE, Alexa
    ALEXABRIDGE_ITEM, AlexaItems, Alexa

The most important part of the configuration is mapping the MisterHouse objects/code you want to present to the module (Echo/Google Home/Etc.). This allows the user to map pretty much anything in MisterHouse to a Echo/GH command.

`ALEXABRIDGE_ADD, <actual object name>, <name you want Echo/GH to see>, <sub used to change the object state>, 
<State mapped to Echo/GH ON command>, <State mapped to Echo/GH OFF command>, <sub used to get the object state>`

- "actual object name" - This is the only required parameter. It is the actual name you gave to an object such as a Insteon or X10 light in MisterHouse. If you are good with the defaults, you can add an object like:

 `ALEXABRIDGE_ADD, AlexaItems, light1`        

- "name you want Echo/GH to see" - This defaults to using the "actual object name" without the $. If want to change the name you say to the Echo/GH to control the object, you can define it here. You can also make aliases for objects so it's easier to remember.

- "sub used to change the object state" - This defaults to 'set' which works for most objects. You can also put a code reference or 'run_voice_cmd'.

- "State mapped to Echo/GH on command" - If you want to set an object to something other than 'on' when you say 'on' to the Echo/GH, you can define it here. Defaults to 'on'.

- "State mapped to Echo/GH OFF command" - If you want to set an object to something other than 'off' when you say 'off' to the Echo/GH, you can define it here. Defaults to 'off'.

- "sub used to get the object state" - If your object uses a custom sub to get the state, define it here. Defaults to 'state' which works for most objects.

- The dim % is the actual number you say to Alexa, so if you say "Alexa,Set Light 1 to 75 %" then the dim % value will be 75.



For more see the MisterHouse local documentation by navigating to the following on your local MisterHouse instillation:
Home > Mr. House Home > Browse Categories > MisterHouse > Update the Documentation 