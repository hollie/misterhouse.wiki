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
Tasmota support for a Tasmota switch.

Make sure your `read_table_A.pl` file contains:
```perl
 elsif ( $type eq "TASMOTA_HTTP_SWITCH" ) {
     require Tasmota_HTTP_Item;
     ( $address, $name, $grouplist ) = @item_info;
     $object = "Tasmota_HTTP::Switch('$address')";
 }
```
This was incorporated into the master branch of MisterHouse #803

## INHERITS
[Tasmota_HTTP_Item](#Tasmota-HTTP-Item)

## items.mht
Defined in `items.mht` as
```perl
#TASMOTA_HTTP_SWITCH,  IP_asddress,   name,    groups
TASMOTA_HTTP_SWITCH,   192.168.1.10,   Kitchen_Light,    Kitchen
```
Or in code as
```perl
$Kitchen_Light = new Tasmota_HTTP::Switch("192.168.1.10");
```
## AUTHOR
Jeff Siddall (jeff@siddall.name)

