***

### Version 4.2 - Released 20170308

* Enhancement [#588](../pull/588) - New DSC module.
* Enhancement [#587](../pull/587) - New Clipsal CBus support added.
* Enhancement [#593](../pull/593) - Individual 1 3 phase mode per PLCBUS device 
* Enhancement [#604](../pull/604) - Added CI tests to check that new pull requests don't break basic MisterHouse functionality. Note: this changes the default exit code to '0' if no errors are present in the code.
* New feature [#589](../pull/589) - Add basic support for ezio8sa.
* New feature [#592](../pull/592) - raZberry: add support for binary sensors 
* New feature [#595](../pull/595) - WGL Rain8Net support
* New feature [#601](../pull/601) - Doorbird support
* New feature [#613](../pull/613) - MySensors support
* Bugfix [#591](../pull/591) - Fix http server behind nginx 

### Version 4.1 - Released 20160221

This is a minor update to release v4.0. It contains all user contributions that were provided after testing the beta for v4.0 plus the perltidy cleanup of the repo.
There should be no functional changes compared to v4.0, this release only makes deployment easier and has some fixes to problems noticed with v4.0.

### Version 4.0 - Released 20160217

* Enhancement - Brand new dynamic web interface IA7 is now the default web interface.
* Enhancement [#388](https://github.com/hollie/misterhouse/issues/388) - Completely rewritten PLM data parser.  This should be better at correctly parsing data.
* Enhancement [#458](https://github.com/hollie/misterhouse/issues/458) - Moved weather-related parameters in the ini file to a specific subsection.
* Enhancement [#392](https://github.com/hollie/misterhouse/issues/392) - Add support for Insteon Microswitches.
* Enhancement [#403](https://github.com/hollie/misterhouse/pull/403) - Add support for parallel port digital IO.
* Enhancement [#422](https://github.com/hollie/misterhouse/pull/422) - Add support for the Pushbullet notification service.
* Enhancement [#470](https://github.com/hollie/misterhouse/pull/470) - Add support for the Raspberry PI zwave board
* Enhancement [#477](https://github.com/hollie/misterhouse/pull/477) - Added Strawberry Perl support.
* Enhancement [#507](https://github.com/hollie/misterhouse/pull/507) - Razberry v2.0.0 support.
* Enhancement [#509](https://github.com/hollie/misterhouse/pull/509) - Better handling of different mail addresses and unicode
* Enhancement [#492](https://github.com/hollie/misterhouse/pull/492) - Improved dimming support for Philips Hue lights
* Enhancement [#510](../pull/510) - Added https support in case you're running after a proxy
* Enhancement [#552](../pull/552) - Added in humidity and heating in Nest support. Note: requires an update of the client permissions. See the pull request.
* Enhancement [#546](../pull/546) - Updated USB_UIRT to work with longer codes.
* Enhancement [#526](../pull/526) - Added ssl_ca_path to jabber connection.
* Enhancement [#536](../pull/536) - Add support for enabling/disabling the status LEDs on the Insteon
* Enhancement [#505](../pull/505) - Improved the multiplexing of operations for PIO, SENSE, and LATCH for OWFS::Switch
* New feature [#469](https://github.com/hollie/misterhouse/pull/469) - Added squeezebox CLI support
* New feature [#471](https://github.com/hollie/misterhouse/pull/471) - Added IOlink door sensor object
* New feature [#508](https://github.com/hollie/misterhouse/pull/508) - Added Venstar T5900 support
* New feature [#511](https://github.com/hollie/misterhouse/pull/511) - Added OpenSprinkler support
* New feature [#529](../pull/529) - Added plcbus support.
* New feature [#488](../pull/488) - MQTT support.
* Example code [#468](https://github.com/hollie/misterhouse/pull/468) - Smoke detector example code
* Bugfix [#420](https://github.com/hollie/misterhouse/issues/420) - Version check now works correctly on all platforms.
* Bugfix [#475](https://github.com/hollie/misterhouse/issues/475) - Restart MisterHouse Voicecommand does not work
* Bugfix [#486](https://github.com/hollie/misterhouse/pull/486) - RRD sensor name bugfix.
* Bugfix [#481](https://github.com/hollie/misterhouse/pull/481) - Fixes for web floorplan view
* Bugfix [#487](https://github.com/hollie/misterhouse/pull/487) - DST fix in IMAP processing.
* Bugfox [#542](../issues/542) - Fix pollen info script fetch after Claritin ended their data service.

### Version 3.1 - Released 3/31/2014

* Bugfix [#224](https://github.com/hollie/misterhouse/issues/224) - Allow mixed case city names in WeatherBug module
* Bugfix [#227](https://github.com/hollie/misterhouse/issues/227) - Remove Weather AWS as it is no longer available
* Bugfix [#232](https://github.com/hollie/misterhouse/issues/232) - Update version checking to match new version system
* Bugfix [#234](https://github.com/hollie/misterhouse/issues/234) - Fix path comparison in Update_Docs to work in windows
* Enhancement [#239](https://github.com/hollie/misterhouse/issues/239) - Use monospace font in web print log
* Enhancement [#253](https://github.com/hollie/misterhouse/pull/253) - Added Notify My Android support
* Enhancement [#235](https://github.com/hollie/misterhouse/pull/235) - Added Google TTS support
* Enhancement [#108](https://github.com/hollie/misterhouse/issues/108) - Added XBMC Notifier
* Bugfix [#244](https://github.com/hollie/misterhouse/issues/244) - Do not move tabbed 'Add' entries in user code
* Bugfix [#210](https://github.com/hollie/misterhouse/issues/210) - Fix bugs in web/bin/ListManager.pl
* Bugfix [#268](https://github.com/hollie/misterhouse/issues/268) - Use html_alias_cache config value for web cache
* Bugfix [#290](https://github.com/hollie/misterhouse/issues/290) - Fix web_hook error related to Audrey Speak
* Enhancement [#257](https://github.com/hollie/misterhouse/issues/257) [#263](https://github.com/hollie/misterhouse/issues/263) - Sound enhancements
* Enhancement [#302](https://github.com/hollie/misterhouse/issues/302) - Add build number to unstable version of MisterHouse
* Enhancement [#317](https://github.com/hollie/misterhouse/issues/317) - Normalize line endings throughout MisterHouse code
* Enhancement [#320](https://github.com/hollie/misterhouse/issues/320) - Add 2 second delay after calling "Restart MisterHouse" to allow for a message to be printed to the log
* Bugfix [#321](https://github.com/hollie/misterhouse/issues/321) - Strip excess whitespace in debug configuration parameter
* Bugfix [#322](https://github.com/hollie/misterhouse/issues/322) - Don't add X10 devices to an Insteon PLM
* Enhancement [#348](https://github.com/hollie/misterhouse/issues/348) - Added emacs mode for editing mht files
* Bugfix [#329](https://github.com/hollie/misterhouse/issues/329) - Dewpoint calculation should occur every time the outdoor humidity is measured and not only at startup
* Enhancement [#382](https://github.com/hollie/misterhouse/pull/382) - Documentation updates
* Enhancement [#362](https://github.com/hollie/misterhouse/pull/382) - Web calendar support (e.g. a Google calendar). Events are show in the web interface and you can enable devices based on calendar entries.
* Bugfix [#340](https://github.com/hollie/misterhouse/pull/340) - USGS river levels site changed format, updated parser.
* Enhancement [#373](https://github.com/hollie/misterhouse/pull/373) - Added Pushover support.
* BugFix [#377](https://github.com/hollie/misterhouse/pull/377) - xpl-stat messages generated from MisterHouse contained invalid message type.
* Enhancement [#376](https://github.com/hollie/misterhouse/pull/376) - Respect end of line comments in CODE definitions contained in mht files.  Allows for using #noloop entries in CODE definitions.
* Enhancement [#357](https://github.com/hollie/misterhouse/pull/357) - Pulled Weather{Warning} out of weather_chance_of_rain.pl, and created weather_warnings.pl with more features.
* Enhancement [#326](https://github.com/hollie/misterhouse/pull/326) - Cbus update to support current CGate 

Insteon Specific Changes

* Bugfix [#212](https://github.com/hollie/misterhouse/issues/212) - Enable dimming of Insteon lights from web
* Enhancement [#164](https://github.com/hollie/misterhouse/issues/164) [#165](https://github.com/hollie/misterhouse/issues/165) - Enable per device user defined min/max and timeout settings
* Enhancement [#181](https://github.com/hollie/misterhouse/issues/181) - Redesign Voice Command creation for easier development.  Add a number of voice commands.
* Bugfix [#57](https://github.com/hollie/misterhouse/issues/57) - Stop Delete Orphans from Freezing up after a Force Reload Code.
* Enhancement [#172](https://github.com/hollie/misterhouse/issues/172) - Add support for Low Battery and Light Messages from Motion Sensors
* Enhancement [#240](https://github.com/hollie/misterhouse/issues/240) - Add Message Stats Voice Commands
* Enhancement [#242](https://github.com/hollie/misterhouse/issues/242) - Add Support for Update_Flags and Update_OnLevel/RampRate for I2 Devices
* Enhancement [#241](https://github.com/hollie/misterhouse/issues/241) - Add ping and stress test routines for diagnostic testing
* Enhancement [#243](https://github.com/hollie/misterhouse/issues/243) - Add on/off commands to PLM Scenes
* Bugfix [#271](https://github.com/hollie/misterhouse/issues/271) - Fix sync_links voice command in ApplianceLinc
* Enhancement [#255](https://github.com/hollie/misterhouse/issues/255) - Add SCENE_BUILD tag to read_table_A files.
* Enhancement [#277](https://github.com/hollie/misterhouse/issues/277) - Improvements to Message Decoder
* Bugfix [#276](https://github.com/hollie/misterhouse/issues/276) - Reset ALDB scan time on successful scan only.
* Enhancement [#213](https://github.com/hollie/misterhouse/issues/213)[#368](https://github.com/hollie/misterhouse/issues/368) - Add support for Link_to_Interface for I2CS devices
* Enhancement [#245](https://github.com/hollie/misterhouse/issues/245) - Add support for triggerlinc devices
* BugFix [#278](https://github.com/hollie/misterhouse/issues/278) [#270](https://github.com/hollie/misterhouse/issues/270) [#281](https://github.com/hollie/misterhouse/issues/281) - Fix bugs with RemoteLinc
* Enhancement [#267](https://github.com/hollie/misterhouse/issues/267) - Add support for I2CS Thermostats
* Enhancement [#282](https://github.com/hollie/misterhouse/issues/282) - Add is_deaf routine
* Enhancement [#266](https://github.com/hollie/misterhouse/issues/266) - Change hop count to moving average
* Enhancement [#286](https://github.com/hollie/misterhouse/issues/286) - Rework the set routine to be more straight forward.
* Bugfix [#258](https://github.com/hollie/misterhouse/issues/258) - Don't stall if ALDB_i2 data received out of order.
* Enhancement [#81](https://github.com/hollie/misterhouse/issues/81) - Allow for log verbosity control on a per device basis
* Enhancement [#85](https://github.com/hollie/misterhouse/issues/85) - Add Sync_All_Links for Multigroup items such as KeypadLincs
* Enhancement [#293](https://github.com/hollie/misterhouse/issues/293) - Complete rewrite of Sync_Links & Delete_Orphans routines.
* Enhancement [#73](https://github.com/hollie/misterhouse/issues/73) - Print list of failed devices after Sync_Links and Delete_Orphans.
* Bugfix [#82](https://github.com/hollie/misterhouse/issues/82) - Detect hangs in Delete Orphans
* Enhancement [#375](https://github.com/hollie/misterhouse/issues/375) - Add support for use of network PLMs.
* Bugfix [#380](https://github.com/hollie/misterhouse/issues/380) - Fix possible lockup events for i1 thermostats.
* Enhancement [#381](https://github.com/hollie/misterhouse/issues/381) - Enable the programming of IntraDevice links on KeyPadLinc.  Enables the follow and off settings necessary to create radio buttons.
* Bugfix [#371](https://github.com/hollie/misterhouse/issues/371) - Clear Failure List when initiating a Sync/Delete All command.  Stops erroneously displaying error report on subsequent batch actions.
* Bugfix [#371](https://github.com/hollie/misterhouse/issues/371) - Fix discrepancy in Data3 interpretation which resulted in a number of link already exists warnings.

***

### v3.0 (20130620)

* 416 Commits, with +22,805/-9,125 lines.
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
* Issue [#220](https://github.com/hollie/misterhouse/issues/220): Enable subdirectories in update_docs and fix pod2html so links actually work
* New Insteon Features
    * Feature [#1](https://github.com/hollie/misterhouse/pull/1): Human readable explanations for NACK messages in the log
    * Feature [#31](https://github.com/hollie/misterhouse/issues/31): Human readable warning when new i2cs devices are added
    * Feature [#32](https://github.com/hollie/misterhouse/issues/32): PLM serial terminal for debugging
    * Feature [#32](https://github.com/hollie/misterhouse/issues/32): Print decoded messages to log
    * Feature [#153](https://github.com/hollie/misterhouse/issues/153): React to AllLink Broadcast messages received from devices
    * Feature [#221](https://github.com/hollie/misterhouse/issues/221): Add documentation to all Insteon files.  
    * Smarter Handling of Message Hop Counts
        * Feature [#47](https://github.com/hollie/misterhouse/issues/47): Allow a hop count of 0
        * Feature [#62](https://github.com/hollie/misterhouse/issues/62): Self adjusting hop counts        
            * The hop count used by MisterHouse for each device will vary depending on the number of hops needed for messages to arrive from the device and the number of retries needed for messages to reach the device.
    * Decrease Message Corruption
        * Feature [#47](https://github.com/hollie/misterhouse/issues/47): Pause between receiving and sending of messages
        * Feature [#47](https://github.com/hollie/misterhouse/issues/47): Increase timeout for peek related messages
        * Feature [#56](https://github.com/hollie/misterhouse/issues/51): Validate Cmd1 of peek related messages
        * Feature [#169](https://github.com/hollie/misterhouse/issues/169): Drop duplicate incomming messages
        * Feature: Pause to allow remaining hops to be transmitted
        * Feature: Pause while devices are sending AllLink commands
    * Additional or Updated Support for Insteon Devices
        * Feature [#160](https://github.com/hollie/misterhouse/issues/160): Update Insteon Irrigation support to work with new Insteon code
        * Feature [#174](https://github.com/hollie/misterhouse/issues/174): Add support for FanLinc devices
        * Feature [#206](https://github.com/hollie/misterhouse/issues/206): Add support for IOLinc devices
        * Feature [#205](https://github.com/hollie/misterhouse/issues/205): Update motion sensor to support battery level tracking
        * Feature [#207](https://github.com/hollie/misterhouse/issues/207): Update RemoteLinc to support battery level tracking
        * Feature [#188](https://github.com/hollie/misterhouse/issues/188): Add support for i2 messages
            * Add "get_engine_version" voice command
            * Use i2 commands for scanning the ALDB of i2 devices
            * Beta Feature [#213](https://github.com/hollie/misterhouse/issues/213): Support for linking i2cs devices within MisterHouse
* Insteon Specific Fixes
    * Issue [#24](https://github.com/hollie/misterhouse/pull/24): MisterHouse registers devices as off when Off_Fast command received
    * Issue [#25](https://github.com/hollie/misterhouse/issues/25): Fix bug in Update_Local_Settings command
    * Better Handling of PLM Scenes
        * Issue [#26](https://github.com/hollie/misterhouse/issues/26), [#29](https://github.com/hollie/misterhouse/issues/29): Don't clear active message if PLM scene doesn't match.
        * Issue [#75](https://github.com/hollie/misterhouse/issues/75): Wait for PLM Scene commands to complete, and resend if an error occurs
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
    * Issue [#52](https://github.com/hollie/misterhouse/issues/52): Fix Link_to_ and Unlink_from_interface voice commands
    * Issue [#63](https://github.com/hollie/misterhouse/issues/63): Fix error in delete orphans which caused the print log to become garbled
    * Issue [#64](https://github.com/hollie/misterhouse/issues/64): Prevent error if PLM is reset
    * Issue [#65](https://github.com/hollie/misterhouse/issues/65): Fix overlooked change in ramp rate
    * Issue [#69](https://github.com/hollie/misterhouse/issues/69): Fix errors in callback namespaces
    * Issue [#83](https://github.com/hollie/misterhouse/issues/83): Validate all commands sent to the PLM
    * Issue [#143](https://github.com/hollie/misterhouse/issues/143): Don't call level command on devices that cannot level
    * Issue [#145](https://github.com/hollie/misterhouse/issues/145): Add error message if root object cannot be found
    * Issue [#154](https://github.com/hollie/misterhouse/issues/154): Catch excess all link failure messages
    * Issue [#158](https://github.com/hollie/misterhouse/issues/158): Don't dump entire buffer if PLM busy message received
    * Issue [#168](https://github.com/hollie/misterhouse/issues/168): Catch and print new link_cleanup_report messages to log
    * Issue [#177](https://github.com/hollie/misterhouse/issues/177): Update PLM Scene States on Change
    * Issue [#57](https://github.com/hollie/misterhouse/issues/57): Redefine Active_Interface on code reload

***

### v2.200 (20130302)

First official release of the github repository. Mainly contains the merged 'HEAD' and 'insteon' branch from the SVN.

### Prior to v2.200

An archived history of changes committed to the old SVN repository can be viewed at [sourceforge](https://sourceforge.net/p/misterhouse/code/2033/log/?path=)