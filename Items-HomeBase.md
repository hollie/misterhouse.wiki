# HomeBase
See [original](http://misterhouse.sourceforge.net/lib/HomeBase.html)

## SYNOPSIS
None

## DESCRIPTION
None

## INHERITS
None

## INI PARAMETERS
None

## METHODS

| Method | Description |
|-------|-------|
| `set_time` | this command was decoded empirically from Starate/WinEVM interaction|

Homebase (Stargate) command is 
``` 
  ##%05AAAALLLLTTSSYYMMDDRRHHMMCC` 
  AAAA = Latitude, LLLL = Longitude, TT=Timezone (05=EST)
  SS="Is daylight savings time used in your area?" (01=Yes)
  YY=Year, MM=Month, DD=Day, RR=DOW (Seems to be ignored, but set as
        Th=01, Wen=02, Tu=04, Mo=08, Sun=10, Sat=20)
  CC=00 (Checksum? doesn't appear to be used)
```

## AUTHOR


## SEE ALSO
None

