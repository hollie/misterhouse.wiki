# Irrigation_Item
See [original](http://misterhouse.sourceforge.net/lib/Irrigation_Item.html)


## SYNOPSIS

## Items.mht

Defined in `items.mht` as
```perl
# First, define your actual irrigation object:
UPB_Rain8, irrigation_controller1, 13, 1
# Then, define the Irrigation_Item(s) and attach the real object:
IRRIGATION, irrigation_controller1, morning_irrigation
IRRIGATION, irrigation_controller1, evening_irrigation

```

## DESCRIPTION
Irrigation Cycle controller - This is an attempt to abstract irrigation control features from the hardware specific device driver. This driver can cycle through specific zones with specified time delays (much like a generic sprinkler controller found on an existing system) This driver has been tested to work with the UPB_Rain8 driver, but should work with any other device object that can turn on/off its zones using the MH support substate syntax ( ->set(on:4);)

## INHERITS

## INI PARAMETERS
None

## METHODS

| Method | Description |
|-------|-------|
| `set(state)` | Start / Stop full irrigation cycle<br/>  state[on/off] = Start/Stop full irrigation cycle |
| `zone_single(zone,state,time)` | Start / Stop single zone<br/>  zone[x] = Single zone to activate/deactivate<br/>  state[on/off] = Start / Stop single zone<br/>  time[x] = Time in seconds for the zone to run |
| `zone_activate(zone,activated)` | Set zone activation part of the cycle<br/>  zone[x] = Zone to set activate/de-activated<br/>  activated[1/0] = Set / unset active zone in full cycle |
| `zone_time(zone,time)` | Set zone cycle time<br/>  zone[x] = Zone to set cycle time<br/>  time[x] = Time in seconds for the zone to run part of the cycle |
| `zone_count(zones)` | Set total zones<br/>  zones[x] = Number of zones as a part of the system (default 8) |
| `zone_hammer(time)` | Set anti-water hammer time (seconds)<br/>  time[x] = Time in seconds for overlapping zones |
| `running()` | Returns (1/0) system running |
| `zone_current()` | Returns [1/0] current zone running |


## AUTHOR
Jason Sharpee - jason@sharpee.com

## SEE ALSO
None



