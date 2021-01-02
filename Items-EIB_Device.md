# EIB_Device
See [original](http://misterhouse.sourceforge.net/lib/EIB_Device.html)

## SYNOPSIS
None

## DESCRIPTION
MisterHouse EIB interface for the EIB Linux kernel driver from TU Wien.

EIB/KNX website: http://konnex.org

TU Wien, System Automation, Automation Systems Group: http://www.auto.tuwien.ac.at/~mkoegler/index.php/eibd

Notes:
```
    Tested with BCU1 (Bus Coupling Unit 1) on the following platforms:
        Red Hat 9 (linux kernel version 2.4.20-8), EIB driver version 0.2.4
        Fedora Core 3 (linux kernel version 2.6.13), EIB driver version 0.2.6.2
    eibd tested with BCU2 backend on
        Gentoo Linux (kernel 2.6.23), bcusdk-0.0.3
```
## INHERITS
None

## METHODS

## INI PARAMETERS
None

## AUTHOR
  09/09/2005  Created by Peter Sjödin peter@sjodin.net<br/>
  20060205    Added EIB access via eibd by Mike Pieper eibdmh@pieper-family.de<br/>
  20090721    Overworked eibd communication by Mike Pieper eibdmh@pieper-family.de<br/> eib_device --> eib_connection to avoid clash with generic device  using only one group socket

## SEE ALSO
None

