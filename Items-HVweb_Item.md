# HVweb_Item
See [original](http://misterhouse.sourceforge.net/lib/HVweb_Item.html)

## SYNOPSIS
```perl 
  $kitchen_light    =  new HVweb_Item('On',    'X10 G1 On');
  $kitchen_light    -> add           ('Off',   'X10 G1 Off');
  $vcr              =  new HVweb_Item('Power', 'IR 45 1 time');
  $vcr              -> add           ('Play',  'IR 46 1 time');

  set $kitchen_light 'On';
  set $vcr 'Play';
```

  
## DESCRIPTION
Control Homevision controller via the Homevision web server

See Homevision documentation for complete list of command formats Configure Homevision Webserver to report command results

## INHERITS
[Generic_Item](Items-Generic_Item)

## INI PARAMETERS
``` 
#homevision_url=<your homevision web server url> 
homevision_url=192.168.1.3
```

## METHODS

## AUTHOR
Joseph Gaston (gastoniere@yahoo.com)

## SEE ALSO
See Homevision documentation for complete list of command formats

