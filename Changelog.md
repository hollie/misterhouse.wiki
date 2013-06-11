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
* Feature [#43](https://github.com/hollie/misterhouse/issues/43): Print log message if there is an error in the user code 
* Insteon Specific Fixes
    * Feature [#1](https://github.com/hollie/misterhouse/pull/1): Add human readable explanations for NACK messages in the log
    * Issue [#24](https://github.com/hollie/misterhouse/pull/24): MisterHouse registers devices as off when Off_Fast command received
    * Issue [#25](https://github.com/hollie/misterhouse/issues/25): Fix bug in Update_Local_Settings command
    * Better Handling of PLM Scenes
        * Issue [#26](https://github.com/hollie/misterhouse/issues/26), [#29](https://github.com/hollie/misterhouse/issues/29): Don't clear active message if PLM scene doesn't match.
        * Issue [#75](https://github.com/hollie/misterhouse/issues/75): Wait for PLM Scene commands to complete, and resend if an error occurs
    * Feature [#31](https://github.com/hollie/misterhouse/issues/31): Provide human readable warning when new i2cs devices are added
    * Feature [#32](https://github.com/hollie/misterhouse/issues/32): New PLM serial terminal for debugging
    * Feature [#32](https://github.com/hollie/misterhouse/issues/32): Detailed formatted insteon message decoding for level 4 debugging
    * Numerous fixes related to the storage and management of link databases
        * Issue [#37](https://github.com/hollie/misterhouse/issues/37): Check for hash existance
        * Issue [#38](https://github.com/hollie/misterhouse/issues/38): Stop trying to write to non existant address
        * Issue [#40](https://github.com/hollie/misterhouse/issues/40): Return 0 if no address
        * Issue [#41](https://github.com/hollie/misterhouse/issues/41): Fix sorting of aldb entries
        * Issue [#44](https://github.com/hollie/misterhouse/issues/44): Ignore hash entries which lack an address
        * Issue [#49](https://github.com/hollie/misterhouse/issues/49): Fix bug which prevented deleting a scene member
        * Feature [#46](https://github.com/hollie/misterhouse/issues/46): Skip remaining 7 peek requests if an address is not in use
        * Issue [#59](https://github.com/hollie/misterhouse/issues/59): Change ALDB Health from Emtpy to Good when adding a link to a device.
        * Issue [#68](https://github.com/hollie/misterhouse/issues/68): Change ALDB Health from Emtpy to Good when adding a link to the PLM.
        * Issue [#74](https://github.com/hollie/misterhouse/issues/74): Track ALDB Version Numbers on Devices
            * The voice command "Scan Changed Device Link Tables" will skip the scanning of devices whose link tables have not changed.
            * Prevent add, update, and delete links actions on devices whose ALDB is out of sync, request that the user re-scan the device.
        * Issue [#90](https://github.com/hollie/misterhouse/issues/90): Fix error causing sync_links to occur out of order
        * Issue [#147](https://github.com/hollie/misterhouse/issues/147): Fix mismatch between on_level created by add_link and update_link
        * Issue [#148](https://github.com/hollie/misterhouse/issues/148): Recover from PLM NACK during sync links
    * Significant Changes to Message Hop Counts
        * Feature [#47](https://github.com/hollie/misterhouse/issues/47): Allow a hop count of 0
        * Feature [#62](https://github.com/hollie/misterhouse/issues/62): Self adjusting hop counts.        
            * The hop count used by MisterHouse for each device will vary depending on the number of hops needed for messages to arrive from the device and the number of retries needed for each device.
    * Decrease Message Corruption
        * Feature [#47](https://github.com/hollie/misterhouse/issues/47): Briefly pause between receiving and sending of messages
        * Feature [#47](https://github.com/hollie/misterhouse/issues/47): Increase the allowed timeout for peek related messages
        * Feature [#56](https://github.com/hollie/misterhouse/issues/51): Validate Cmd1 of peek related messages before storing
        * Feature [#169](https://github.com/hollie/misterhouse/issues/169): Add sophisticated filter to catch duplicate messages
        * Feature: Pause to allow remaining hops to be transmitted
        * Feature: Pause while devices are sending AllLink commands
    * Issue [#52](https://github.com/hollie/misterhouse/issues/52): Fix Link_to_ and Unlink_from_interface voice commands
    * Issue [#63](https://github.com/hollie/misterhouse/issues/63): Fix error in delete orphans which caused the print log to become garbled
    * Issue [#64](https://github.com/hollie/misterhouse/issues/64): Prevent error if PLM is reset
    * Issue [#65](https://github.com/hollie/misterhouse/issues/65): Fix overlooked change in ramp rate
    * Issue [#69](https://github.com/hollie/misterhouse/issues/69): Fix errors in callback namespaces
    * Issue [#83](https://github.com/hollie/misterhouse/issues/83): Validate all commands sent to the PLM
    * Support for Additional Insteon Devices
        * Feature [#160](https://github.com/hollie/misterhouse/issues/160): Update Insteon Irrigation support to work with new Insteon code
        * Feature [#174](https://github.com/hollie/misterhouse/issues/174): Add support for FanLinc devices
        * Feature [#206](https://github.com/hollie/misterhouse/issues/206): Add support for IOLinc devices
        * Feature [#205](https://github.com/hollie/misterhouse/issues/205): Update motion sensor to support battery level tracking
        * Feature [#207](https://github.com/hollie/misterhouse/issues/207): Update RemoteLinc to support battery level tracking
        * Feature [#188](https://github.com/hollie/misterhouse/issues/188): Add support for i2 messages
            * Add "get_engine_version" voice command
            * Use i2 commands for scanning the ALDB of i2 devices
            * Beta Feature [#213](https://github.com/hollie/misterhouse/issues/213): Add initial support for linking i2cs devices within MisterHouse
    * Issue [#143](https://github.com/hollie/misterhouse/issues/143): Don't call level command on devices that cannot level
    * Issue [#145](https://github.com/hollie/misterhouse/issues/145): Add error message if root object cannot be found
    * Feature [#153](https://github.com/hollie/misterhouse/issues/153): MisterHouse will now react to AllLink Broadcast messages received from devices.
    * Issue [#154](https://github.com/hollie/misterhouse/issues/154): Catch excess all link failure messages
    * Issue [#158](https://github.com/hollie/misterhouse/issues/158): Don't dump entire buffer if PLM busy message received
    * Issue [#168](https://github.com/hollie/misterhouse/issues/168): Catch and print new link_cleanup_report messages to log
    * Issue [#177](https://github.com/hollie/misterhouse/issues/177): Update PLM Scene States on Change
    * Issue [#57](https://github.com/hollie/misterhouse/issues/57): Redefine Active_Interface on code reload





***

# v2.200 (20130302)

First official release of the github repository. Mainly contains the merged 'HEAD' and 'insteon' branch from the SVN.