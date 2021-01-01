# Clipsal_CBus
See [original](http://misterhouse.sourceforge.net/lib/Clipsal_CBus.html)

## SYNOPSIS
Support for Clipsal CBus.

## DESCRIPTION
This module adds support for Clipsal CBus automation systems, and is a refactor of the original cbus.pl code by Richard Morgan and Andrew McCallum.

***

IMPORTANT 

You must change the C-Gate configuration files found under the 'config' directory. 

In `C-GateConfig.txt`: Change global-event-level from 5 to 7, the new line will be: 
```
global-event-level=7
```
In `access.txt`: Add a new line with your subnet, *** eg. if your IP address is 192.168.72.42, then add the following line: 
```
interface 192.168.72.255 Program
```
***

### How CGate integrates with MisterHouse
All CBus objects (i.e. the CGate interface, groups and units) are defined in a standard mht file. MisterHouse creates objects from the mht file at `$Reload`, and subsequently creates corresponding voice command objects on the next `$Reload`. As the MisterHouse objects are created, their details (e.g. address, name) are added to a hash of hashes (one each for Groups and Units) which is used to map a received CBus message back to an MisterHouse object.

On `$Relaod`, this module checks to see if there is a hash of group objects. If not, presumably we haven't defined any group objects in mht file, so we walk the tree of objects in CBus, and output to results to a generated mht file. So, all that's needed to get going is to:

1. Create an mht file with just a CGate object defined. There is an example in the code directory. 
1. Define the CBus settings in the ini file (see below) 
1. Run MisterHouse to generate an mht file (typically called `cbus.mht.generated`) 
1. Rename the generated mht file to make it valid (e.g. cbus.mht) 
1. Edit the mht file as required, e.g. to add group objects to MisterHouse groups 
1. reload 
1. Enjoy (and report bugs)

The `$object_v`s are all voice commands, and in this version they are NOT used to control a Cbus device from the web. Each CBus group object has its own `set()` method which ensures that any actions are reflected both in MisterHouse and on the CBus. Therefore, any changes to CBus are reflected in the web interface in real time.

Each `$v_object` is tied to its respective `$object`. In program control (testing the state of an `$object`, or setting a `$object`) are all performed against the `$object`, although you can set the `$v_object`, its state will not reflect any updates from the actual CBus.

Remember, the CBus is interactive, it can receive as well as issue commands.

So, you should always use the `$object` in your code, as it has its own `set()` method. Notice how the last `'set_by'` directive was also passed, this is to ensure that we do not create endless message loops. When the `set()` sub is called the actual CBus device is set to that state assuming it was not the CBus that actually initiated this set in the first place. For example, in user code, you might use something like this:-
```perl
 if (time_now "$Time_Sunset") {
    speak "I just turned the entry light on at $Time_Now";
    $Front_Entrance_Light->set('on','user code');
 }
```
CGate itself repeats all commands received back to MisterHouse via the CBus monitor. Therefore MisterHouse listens for these commands and then sets the appropriate `$object`, but this is ignored if MisterHouse was in fact the source of the set.

When MisterHouse starts up, the cbus code will automatically attempt to sync MisterHouse to the current state of CGate. CGate of course, will reflect the physical state of the CBus network. When the sync is complete, the $CBus_Sync will be set ON.

## INI PARAMETERS
```
#=============== Category = CBus 
cbus_project_name = CARLYLE 
cgate_mon_address = 192.168.1.180:20024 
cgate_talk_address = 192.168.1.180:20023 
cbus_dat_file = cbus.xml  #deprecated from original cbus.pl code 
cbus_mht_file = cbus.mht.generated 
cbus_category_prefix = cbus_ #deprecated from original cbus.pl code 
cbus_ramp_speed = 0
```
## FUNCTIONS

| Function | Description |
|--------|------------|
| `debug( $message, $level )`  | Provides a standard logging function for the CBus packages. |
| `generate_voice_commands ()` | Generates voice commands corresponding to the CBus group objects. When a new CGate object is instantiated, it adds a post reload hook into &main to run this function. |

## AUTHOR
Richard Morgan, omegaATbigpondDOTnetDOTau,  Andrew McCallum, Mandoon Technologies, andyATmandoonDOTcomDOTau Jon Whitear, jonATwhitearDOTorg

## VERSION HOSTORY
03-12-2001 Modified to support c-gate 1.5 <br/>
23-06-2002 Monitor: Source name now works, and shows 'MH' is source 0 <br/>
05-07-2002 Modified for cbus_dat.csv input file support Added groups and set_info support <br/>
06-07-2002 Minor changes to support new cbus_builder Modified to support global %cbus_data hash removed make_cbus_file(), replaced with cbus_builder.pl <br/>
11-07-2002 Added announce flag to cbus_dat.csv, and conditional speak flag $announce <br/>
19-09-2002 Fixed bug in cbus_set() that prevented dimming numeric % set values being accepted. Dimming now works. <br/>
21-09-2002 Modified cbus_groups and cbus_catagories to read from input file rather than hard coded Put in config item cbus_category_prefix Comments in input file now allowed Fixed some other minor things <br/>
22-09-2002 V2.0 Collapsed cbus_talker.pl, cbus_builder.pl and cbus_monitor.pl into one new file, cbus.pl. Now issued as V2.0.

V2.1 Fixed up some menu uglies. Improved coding in monitor loop Fixed up code labels, docs etc

V2.2 Changed all speak() calls to say 'C-Bus' rather than 'CBus', so the diction is correct

V2.2.1 Fixed minor bug in cbus monitor start voice command

V2.2.2 Implemented; oneshot device type cbus_oneshot_log config param

V2.2.3 Made the dump_cbus_data format pretty HTML tables

V3.0 2008-02-04 Fixed to work with C-Gate Version: v2.6.1 (build 2236) Latest version as of June 2008 Now reports the name of the source unit that modified a group level. Added ability to scan CGate for groups and output to config file. Configuration only requires running Builder to scan cgate and build XML file, then commanding MisterHouse to "reload code". Job Done. Customisation if wanted can be done through the config file. Changed config file to XML format. Builder command auto scans CGate if no config file exists. Fixed interpretation of dimming commands. PROD is the default state. In PROD, no option to stop comms. Changed DEV to DEBUG for commonality. Monitor and Talker attempt to always run unless in DEBUG state.

V3.0.1 2013-11-22 Fixed to work with C-Gate Version: v2.9.7 (build 2569), which returns cbus addresses in the form NETWORK/APPLICATION/GROUP rather than //PROJECT/NETWORK/APPLICATION/GROUP. Add logging to aid debugging cbus_builder Contributed by Jon Whitear <jonATwhitearDOTorg>

V3.0.2 2013-11-25 Add support for both formats of return code, i.e. NETWORK/APPLICATION/GROUP and //PROJECT/NETWORK/APPLICATION/GROUP.

V3.0.3 2013-11-28 Test debug flag for logging statements.

V4.0 2016-03-25 Refactor cbus.pl into Clipsal_CBus.pm, CGate.pm, Group.pm, and Unit.pm, and make CBus support more MisterHouse "native".

