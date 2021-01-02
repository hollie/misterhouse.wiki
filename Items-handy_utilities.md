# handy_utilities
See [original](http://misterhouse.sourceforge.net/lib/handy_utilities.html)

## SYNOPSIS
None

## DESCRIPTION
Handy utilities of all shapes and sizes

## INHERITS
None

## INI PARAMETERS
None

## METHODS
| Method | Description |
|-------|-------|
| `write_mh_opts` | This function will add or edit MisterHouse parameters in the user's ini file. It will make a backup of the ini file, and it doesn't remove any comments in the file. The first argument is a hash of parameters to set. The second (optional) argument is the ini file you want to modify, and the third (optional) argument is set to 1 if you want to log the change.<br/><br/>Examples:<br/>`  write_mh_opts({"photo_dir" -> $state}, undef, 1);`<br/>`  write_mh_opts(%parms);`|


## AUTHOR
Bruce Winter bruce@misterhouse.net

## SEE ALSO
None
