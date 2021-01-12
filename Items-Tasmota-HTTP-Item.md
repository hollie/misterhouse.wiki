# Tasmota HTTP Item

## SYNOPSIS

## DESCRIPTION
Basic Tasmota support using the HTTP interface rather than MQTT.

This module currently supports Tasmota switch type devices but other devices can be added with extra packages added

The Tasmota device needs to be setup with a rule to send HTTP requests to MisterHouse if two-way communication is desired.  For example, a Sonoff Mini switch input can be sent to MisterHouse with the rule:
```
  Rule1 ON Power1#State DO WebSend [192.168.0.1:80] /SET;none?select_item=Kitchen_Light&select_state=%value% ENDON
```
## INHERITS
[Generic_Item](Items-Generic_Item)

## INI PARAMETERS

## METHODS

# Tasmota_HTTP Switch
## SYNOPSIS

## DESCRIPTION
MisterHouse support for a Tasmota switch.

Make sure your `read_table_A.pl` file contains:
```perl
 elsif ( $type eq "TASMOTA_HTTP_SWITCH" ) {
        require Tasmota_HTTP_Item;
        my ( $output );
        ( $address, $name, $output, $grouplist ) = @item_info;
        $object = "Tasmota_HTTP::Switch('$address', '$output')";
 }
```
This was incorporated into the master branch of MisterHouse TBE

## INHERITS
[Tasmota_HTTP_Item](#Tasmota-HTTP-Item)

## items.mht
Defined in `items.mht` as
```perl
# TASMOTA_HTTP_SWITCH,   IP_address,  name,   POWER1,   groups
TASMOTA_HTTP_SWITCH,   192.168.1.10,   Kitchen_Light, POWER1,   Kitchen
```
Or in code as
```perl
$Kitchen_Light = new Tasmota_HTTP::Switch("192.168.1.10", "POWER1");
```
Where:
`192.168.1.10` is the IPv4 address or hostname of the Tasmota device

`POWER1` is the name of the Tasmota output to control (POWER1 if not specified)

# Tasmota_HTTP Fan
## SYNOPSIS

## DESCRIPTION
MisterHouse support for a Tasmota fan.

Make sure your `read_table_A.pl` file contains:
```perl
 elsif ( $type eq "TASMOTA_HTTP_FAN" ) {
     require Tasmota_HTTP_Item;
     ( $address, $name, $grouplist ) = @item_info;
     $object = "Tasmota_HTTP::Fan('$address')";
 }
```

## INHERITS
[Tasmota_HTTP_Item](#Tasmota-HTTP-Item)

## items.mht
Defined in `items.mht` as
```perl
#TASMOTA_HTTP_SWITCH,  IP_asddress,   name,    groups
TASMOTA_HTTP_SWITCH,   192.168.1.10,   Kitchen_fan,    Kitchen
```
Or in code as
```perl
$Kitchen_fan = new Tasmota_HTTP::Fan("192.168.1.10");
```

## AUTHOR
Jeff Siddall (jeff@siddall.name)

