# X10_Items
See [original](http://misterhouse.sourceforge.net/lib/X10_Items.html)

This item is for controlling X10 lamp modules and light switches. It is derived from `Serial_Item` and the strings it sends are like Serial Items, except an 'X' prefix is prepended to indicate an X10 command. The X strings are converted by one of the various X10 interfaces into the appropriate commands for that interface.

## SYNOPSIS

## Items.mht
Defined in `items.mht` as
```perl
  X10I, A1, Test_light, Bedroom, cm11, preset resume=80
```
If a single character is used (e.g. X10_Item 'D'), commands apply to all X10_Items with that house code. The 'on' and 'off' states are translated to ALL_ON and ALL_OFF commands for that house code. For example:
```perl
  $v_test_lights = new Voice_Cmd 'All lights [on,off]';
  $test_lights   = new X10_Item 'O';
  set $test_lights $state if $state = said $v_test_lights;
```
The toggle and various brightness commands can be sent to a house code only item. The command will be sent to each X10_Item defined with the same house code. This might produce undesired results, particularly when changing brightness levels. See the Group item for a better way to do that.

If you are using more than one X10 interface and you want to control an X10_Item with a specific interface, use the optional interface argument. For example, if you want to control the local module on a RF Transceiver, you can tell mh to use the RF CM17 interface, like this:
```perl
  $test_light = new X10_Item('A1', 'CM17');
```
The various brightness commands (60%, +20, -50%) all work even on dumb modules that only support on, off, dim, and brighten. X10_Item keeps track of changes it makes to the brightness level and converts any absolute brightness settings into relative changes. Since these dumb modules typically don't have two-way capability, the item will be out of sync if changes are made locally at the switch. Also, if the module was off, it will first be turned to full on, since the older modules can not be dimmed from an off state.

After doing one or more bright/dim/on/off commands, you can query the current brightness level of a device with the level method. For example:
```perl
  if ($state = state_now $pedestal_light) {
    my $level = level $pedestal_light;
    print_log "Pedestal light state=$state, level=$level"
  }
```
It is much better to use one the newer (more expensive) direct dim and two-way capable modules, such as the X10 LM14A lamp module. The X10_Item supports both the newer extended data dim commands used by the LM14 and Leviton switches (64 brightness levels), and the older preset dim commands used by PCS and Switchlinc switches (32 brightness levels).

Set the 3rd X10_Item parm to specify the option flags that correspond to your lamp module or switch. Valid flags are:
```
  'lm14'        - for X10 LM14, uses extended data dim commands, remembers dim level when off 
  'preset'      - same as lm14 
  'preset2'     - same as lm14 and preset, except send on after direct dims, required by some Leviton switches 
  'preset3'     - same as lm14 and preset, except uses older preset dim commands, for Switchlinc and PCS 
  'resume=##'   - module resumes from off at ## percent 
  'transmitter' - special case, see X10_Transmitter
```
Option flags are case insensitive. Separate multiple option flags with a space.

For example:
```perl
  $test_light2 = new X10_Item('O7', undef, 'preset resume=81');
  $v_test_light2 = new Voice_Cmd("Set test light to [on,off,bright,dim,5%,10%,20%,30%,40%,50%,60%,70%,80%,90%]");
  set $test_light2 $state if $state = said $v_test_light2;
```
If the newer extended data dim commands are to be used, then the brightness level is converted into a &P## command and passed to the X10 interface. You can also use them directly, using &P## (## = 1->64) as shown in this example:
```
  $test_light1 = new X10_Item('O7', 'CM11', 'LM14');
  $v_test_light1 = new Voice_Cmd("Set test light to [on,off,bright,dim,&P3,&P10,&P30,&P40,&P50,&P60]");
  set $test_light1 $state if $state = said $v_test_light1;
```
Note: not all of the X10 interfaces support this command.

The older direct dim method used the two Preset Dim X10 commands. The 32 brightness levels are sent by combining a house code with one of the two Preset Dim commands, using the following table:
```
  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15   PRESET_DIM1
  M  N  O  P  C  D  A  B  E  F  G  H  K  L  I  J

  16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31  PRESET_DIM2
  M  N  O  P  C  D  A  B  E  F  G  H  K  L  I  J
```
Note: not all of the X10 interfaces support this command.

Since this item is inherits from [Generic_Item](Items-Generic_Item), you can use the `set_with_timer` method. For example, this event will turn on a on a warning light to 20% for 5 seconds:
```perl
  set_with_timer $watchdog_light '20%', 5 if file_unchanged $watchdog_file;
```


## INHERITS
[Generic_Item](Items-Generic_Item)

# X10_Interface

## INI PARAMETERS


## METHODS

| Method | Description |
|-------|-------|
| `new('house code[unit number]' [, 'interface'\|undef [, 'option flags']])` | `house code[unit number]` - The first argument is required and is either a house code by itself or a house code and unit number. Note that the X10 unit code is numbered either 1->16 or 1->9,A->G. For example device 16 in house code P could be P16 or PG<br>`interface` - Optional, specifies which X10 interface to use<br/>`option flags` - Optional, specifies one or more module options (see below) |
| `set('state')` | Sets the item to the specified state<br/>  `'on'`<br/>`  'off'`<br/>`  'toggle'     - toggles between on and off`<br/>`  'brighten'`<br/>`  'dim'`<br/>`  '+##'        - increase brightness by ## points`<br/>`  '-##'        - decrease brightness by ## points`<br/>`  '##%'        - set brightness to ## percent`<br/>`  '+##%'       - increase brightness by ## percent`<br/>`  '-##%'       - decrease brightness by ## percent`<br/>`  'double on'  - on some modules this sets full brightness at ramp rate`<br/>`  'double off' - on some modules this sets 0 brightness immediately`<br/>`  'triple on'  - same as double on, but immediate`<br/>`  'triple off' - same as double off`<br/>`  'status'     - requests status from a two-way capable module`<br/>`  'manual'     - sends house code and unit number without a command `<br/>These states are rarely used and provided for special cases`<br/>`
  '&P##', 'PRESET_DIM1', 'PRESET_DIM2', 'ALL_LIGHTS_OFF', 'HAIL_REQUEST', `<br/>`  'HAIL_ACK', 'EXTENDED_CODE', 'EXTENDED_DATA', 'STATUS_ON', 'STATUS_OFF', 'Z##'`<br/>Note: not all states are supported by all lamp modules and X10 interfaces. |
| `set_receive` | Update the state and level when X10 commands are received |
| `set_x10_level` | Recalculates state whenever state is changed |
| `level` | Returns the current brightness level of the item, 0->100 |

## INHERITED METHODS

| Method | Description |
|-------|-------|
| `state` | Returns the last state that was received or sent |
| `state_now` | Returns the state that was received or sent in the current pass |


## AUTHOR

## SEE ALSO


# X10_Appliance

## DESCRIPTION
Same as `X10_Item`, except it has only has pre-defined states 'on' and 'off'

## INHERITS
[X10_Item](#X10_Item)

# X10_Transmitter

## SYNOPSIS

## DESCRIPTION
Like an `X10_Item,` but will not be set by incoming X10 data. Simulates transmit only devices like keypads. Can be used in place of X10_Item if you have complicated code that might get into a loop because we are not ignoring incoming X10 data for transmit-only devices.

## INHERITS
[X10_Item](#X10_Item)


# X10_Garage_Door
For the Stanley Garage Door status transmitter.

## INHERITS
[X10_Item](#X10_Item)


## SEE ALSO
See `mh/code/public/Danal/Garage_Door.pl`

# X10_IrrigationController

## DESCRIPTION
For this sprinkler device: ~~http://ourworld.compuserve.com/homepages/rciautomation/p6.htm~~ Broken link which looks the same as the IrrMaster 4-zone sprinkler controller listed here: ~~http://www.homecontrols.com/product.html?prodnum=HCLC4&id_hci=0920HC569027~~ Broken link

## INHERITS
[X10_Item](#X10_Item)

## SEE ALSO
More info at: ~~http://ourworld.compuserve.com/homepages/rciautomation/p6.htm~~ Broken link This looks the same as the IrrMaster 4-zone sprinkler controller listed here: ~~http://www.homecontrols.com/product.html?prodnum=HCLC4&id_hci=0920HC569027~~ Broken link


# X10_Switchlinc 
For the Switchlinc contrllers

## SYNOPSIS
```perl 
  # Just picked this device to use to send the clear
  $Office_Light_Torch->set("clear");
  # Send a command to each group member to make it listen
  $SwitchlincDisable->set("off");
  # Just picked this device item to send the command
  $Office_Light_Torch->set("disablex10transmit");
```
## DESCRIPTION
Inherts all the functionality from [X10_Item](#X10_Item)  and adds the following states:
```
  'clear'
  'setramprate'
  'setonlevel'
  'addscenemembership'
  'deletescenemembership'
  'setsceneramprate'
  'disablex10transmit'
  'enablex10transmit'
```
Also sets the `'preset3'` X10_Item option which causes the older Preset Dim commands to be used for setting the brightness level directly.

## INHERITS
[X10_Item](#X10_Item)


## SEE ALSO
See the [Switchlinc 2380 manual](http://cache-m2.smarthome.com/manuals/2380_web.pdf) for more information.


# X10_TempLinc

## SYNOPSIS
```perl 
  $Garage_TempLinc = new X10_TempLinc('P')
```
  request current temperature
```perl
  $Garage_TempLinc->set(STATUS);
```
  handle temperature changes as reported by the sensor
```perl
  if (state_now $Garage_TempLinc)
  {
    speak "The temperature in the garage is now $Garage_TempLinc->{state}";
  }
```
## DESCRIPTION
This is smarthome.com part number 1625 it can be setup to request temperature with the STATUS state, or automatically send out temperature change it uses the same temperature translation that the RCS bi-directional thermostat uses. It should use its own house code because it needs unit codes 11-16 to be used to received the preset_dim commands for temperature degrees. However, in theory, (I hevn't tried it yet), you could used the same house code with unit codes 1-10 if absolutely needed.

## INHERITS
[X10_Item](#X10_Item)

# X10_Ote 
Supports the OTE X10 thermostat from Ouellet Canada.

## INHERITS
[X10_Item](#X10_Item)

# X10_Sensor

## SYNOPSIS
```perl 
  $sensor_hall = new X10_Sensor('A4', 'sensor_hall', 'MS13');
  $work_room_motion = new X10_Sensor('CA', 'work_room_motion', 'motion');
  $work_room_bright = new X10_Sensor('CB', 'work_room_bright', 'brightness');
```

.## Items.mht
Defined in `items.mht` as
```perl
  X10MS,      XA2AJ,  sensor_bathroom,       Sensors|Upstairs
  X10MS,       A4,    sensor_hall,           Sensors|Downstairs,  MS13

  X10MS,      CA,    work_room_motion,       Sensors|Motion_Sensors,      Motion
  X10MS,      CB,    work_room_brightness,   Sensors|Brighness_Sensors,   Brightness
  X10MS,      CA,    work_room_sensors,      Sensors,                  MS13    # This detects both motion and brightness
```
With MS13 specified, it will return states named motion, still, light, and dark. With Motion specified, it will return only the motion and still states. With Brightness specified, it will return only the light and dark states. In all cases, methods light and dark will return the current light/dark state.

Examples:
```perl
  set_with_timer  $light1 ON, 600 if $work_room_motion eq 'motion';

  speak 'It is dark downstairs' if dark $sensor_downstairs;
```
Without the MS13 or Brightness type, the light/dark codes will be ignored.

## DESCRIPTION
Do you have any of those handy little X10 MS12A battery-powered motion sensors? Here's your answer - use the X10_Sensor instead of the `Serial_Item` when you define it, and your house will notice when your sensor hasn't been tripped in 24 hours, allowing you to check on the batteries.

If you have an sensor that detects and sends codes for daytime and nighttime (light and dark levels), pass in a optional type MS13, Motion, or Brightness. For the id, you can use the 2 character, or 5 character X10 code.

## INHERITS
[X10_Item](#X10_Item)


## AUTHOR
Ingo Dean



