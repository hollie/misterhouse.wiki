# MSN
See [original](http://misterhouse.sourceforge.net/lib/MSN.html)

## SYNOPSIS
Example usage:
```perl
  $client->connect('username','password', '', {
      Status  => \&Status,
      Answer  => \&Answer,
      Message => \&Message,
      Join    => \&Join}  , 0 );

  while (1) {
      print '.';
      select undef, undef, undef, .1;
      $client->process(0);
  }
```
## DESCRIPTION
Downloaded from: ~~http://www.wiredbots.com/tutorial.html~~ Broken link  ~~http://adamswann.com/library/2002/msn-perl/~~ Broken link

Protocol info: http://www.hypothetic.org/docs/msn/

Related project that uses MSN.pm with different mods here: ~~http://webmessenger.sourceforge.net~~ Broken link

Changes:

  04/27/2002 : Bruce Winter (bruce@misterhouse.net)
  Split &process out of &connect, so we can make it non-blocking.

## INHERITS

## INI PARAMETERS

## METHODS

## AUTHOR


## SEE ALSO
None




