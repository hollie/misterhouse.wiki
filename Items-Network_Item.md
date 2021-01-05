# Network_Item
See [original](http://misterhouse.sourceforge.net/lib/Network_Item.html)

## SYNOPSIS
```perl 
  use Network_Item;

  $network_house = new Network_Item('192.168.0.2',  10);
  $network_hp    = new Network_Item('192.168.0.66', 20);

  print_log "house just changed to $state" if      $state = state_changed $network_house;
  print_log "house is $state" if new_second 15 and $state = state $network_house;
```

## Items.mht
Defined in `items.mht` as
```perl
#
#NETWORK        IP_ADDRESS      NAME            Grouplist       Interval        MAC_ADDRESS
NETWORK,        192.168.4.25,   HTPC_Mini,      HTPC|HomeGym,   120,    00:1C:C0:AB:CD:AE
```

## DESCRIPTION
This object simply pings the specified address and sets its state according to status

2011-07-30 MKB Enhanced with WakeOnLan functionality

## INHERITS
[Generic_Item](Items-Generic_Item)

## INI PARAMETERS

## METHODS

| Method | Description |
|-------|-------|
| `new($address, $interval)` | `$address` - IP address of the box you want to ping<br/>`$interval` - How often to ping (in seconds) |

## AUTHOR

## SEE ALSO





