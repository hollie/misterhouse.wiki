***

# Upcoming in next release

* Bugfix [#77](https://github.com/hollie/misterhouse/issues/77): in xPL message handling that missed messages when a space was present in the value section of a key/value pair
* Feature [#33](https://github.com/hollie/misterhouse/issues/33): Added initial support for TTS on OS X using the native TTS program. Does not support pushing audio to other devices yet.
* Feature [#123](https://github.com/hollie/misterhouse/issues/123): Version is now kept in a single location (VERSION file in the root of the MisterHouse folder)
* Feature [#130](https://github.com/hollie/misterhouse/pull/130): Added support for xPL x10 hardware.
* Feature [#131](https://github.com/hollie/misterhouse/pull/131): Added support for Philips Hue light hardware.
* Issue [#133](https://github.com/hollie/misterhouse/pull/133): Removed tracking script from doc page.
* Lots and lots of documentation updates
* Naming of the program is now consistently MisterHouse.
* Issue [#30](https://github.com/hollie/misterhouse/pull/30): Fallback to distributed remarks file if no user file defined for tagline.pl

Insteon Specific Fixes
* Feature [#1](https://github.com/hollie/misterhouse/pull/1): Add human readable explanations for NACK messages in the log
* Issue [#24](https://github.com/hollie/misterhouse/pull/24): MisterHouse registers devices as off when Off_Fast command received
* Issue [#25](https://github.com/hollie/misterhouse/issues/25): Fix bug in Update_Local_Settings command
* Issue [#26](https://github.com/hollie/misterhouse/issues/1), [#29](https://github.com/hollie/misterhouse/issues/29): Better handling of sequential PLM Scenes.

***

# v2.200 (20130302)

First official release of the github repository. Mainly contains the merged 'HEAD' and 'insteon' branch from the SVN.