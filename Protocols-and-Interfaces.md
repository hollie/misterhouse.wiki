MisterHouse has support for the following interfaces and protocols.


| Protocol or Interface | How-to guide | Items and Modules | Comment |
|-----------------------|--------------|-------------------|---------|
| [1-wire](https://en.wikipedia.org/wiki/1-Wire) | [1-Wire Examples](1-Wire-Examples)<br/>[1-Wire-Pressure-Gauge](1-Wire-Pressure-Gauge)<br/>[1-Wire-Reliability](1-Wire-Reliability)<br/>[1-wire temperature](1-wire-temperature)<br/>[1-Wire iButton](One-Wire---iButton)<br/>[iButton](iButton)| [OneWire xAP](Items-Items-OneWire_xAP)<br/>[iButton](Items-iButton) | Sensors and i/o devices (via xAP, owfs, and directly. Example: temperature sensors like DS1820 DS18S20 DS18B20, 1-wire weather station (via OWW daemon) and iButtons | 
| ACID client | | [Audrey CID](Items-Audrey_CID)<br/>[Audrey Play](Items-Audrey_Play) | Audrey, phone | 
| ACT TI103 | [ACT TI103](act-ti103) | | Powerline interface |
| [Applied Digital](http://www.appdig.com/adicon_new/ocelot.htm) | [Ocelot](OcelotWindows)| | Inc CPU-XA, Ocelot, and Leopard Powerline, IR, and I/O interface |
| Amazon Alexa |[Native Hue emulation](Amazon-Echo-and-Google-Home-Local-Integration-using-MH-native-Hue-Emulation)<br/>[Integrating with HA-Bridge](Echo-integration-using-amazon-echo-ha-bridge) |[Native Hue emulation](Items-AlexaBridge) | Note the 2 techniques, one only uses MisterHouse, the other requires HA-Bridge to be installed |
| [Asterisk](https://www.asterisk.org/) | | | |
| [AudioTron](https://en.wikipedia.org/wiki/AudioTron) | | [Audiotron Player](Items-AudiotronPlayer) | Turtle Beach whole-house audio system |
| BetaBrite | | | |LED display |
| BH24 | [BH24](BH24) | [X10 BX24](Items-X10_BX24)| RF transmitter/receiver (AKA BX24-AHT) |
| Bluetooth | | | via xAP |
| [CADDX nx8e](https://www.cunninghamsecurity.com/nx-8/) | | [Caddx](Items-caddx) | Alarm panel |
| [C-bus](https://www.se.com/uk/en/product-range-presentation/2216-c-bus/) | [c-bus](c-bus) | [c-bus](Items-Clipsal_CBus)<br/>[PLCBUS](Items-PLCBUS)| Clipsal CGATE powerline interface |
| [Concept 4000](http://assetcloud.innerrange.com/ProductFiles/1678-630026_C4000User-V8_0-Full.pdf) | | [ConceptZone](Items-ConceptZone) | Alarm Panel |
| [Crystalfontz](https://www.crystalfontz.com/) | | | LCD display |
| Cue Kat | | | Barcode scanner |
| [Cybiko](https://en.wikipedia.org/wiki/Cybiko) | [Cybiko](Cybiko) | | Wireless messenger |
| [Davis Weather Master II](https://www.davisinstruments.com/) | | [Davis Vantage Pro 2](Items-Weather_davisvantageproii)<br/>[Davis WM2](Items-Weather_daviswm2)  | Weather Stations |
| DSC alarm panel | [DSC5401 PC interface](DSC5401-PC-interface) | [DSC](Items-DSC)<br/>[DSC5401](Items-DSC5401)<br/>[DSC_Alarm](Items-DSC_Alarm)| via PC5400 or PC interface interface|
| [EIB](https://www.kunbus.com/european-installation-bus.html) | [EIB HowTo](EIBHowTo) | [EIB_Device](Items-EIB_Device)<br/>[EIB_Items](Items-EIB_Items) | European Installation Bus Powerline interface |
| EIO  | | | Ethernet I/O board by Hugh Duff |
| ELK-924 | [Elk M1](Elk-M1)| | I/O interface |
| [ER1](https://en.wikipedia.org/wiki/Evolution_Robotics) | | | Evolution Robotics robot |
| HAI Omnistats | [Omnistat](Omnistat)<br/>[hai_stats](hai_stats)| | Wired programmable thermostats RC-80, RC-90 and the newer Omnistat2 |
| HomeBase | | [HomeBase](Items-HomeBase)| Powerline, IR, and I/O interface |
| [HomeVision](https://homevisiontech.com) | | [Homevision](Items-Homevision)<BR/>[Homevision Web_Item](Items-HVweb_Item) | Powerline, IR, and I/O interface |
| Http | [Customising the Web interface](Customising-Web)<br/>[ia5 customization](ia5-web-interface-customization)<br/>[IA7](Modern-Web-Interface---IA7)<br/>[(Web Cameras]((web)Cameras)<br/>[Thorsten's Web Interface](Thorsten's-HA-Webinterface)<BR/>[Web interface authentication](Web-interface-authentication)<BR/>[WebControl-CIA](WebControl-CIA)<BR/>[Web Pages](WebPages) |[Http server](Items-http_server)<br/>[Http server aog](Items-http_server_aog)<br/>[Http Utilities](Items-http_utils)<br/> [Web Services](Items-WebServices) | |
| [iButton](https://www.maximintegrated.com/en/products/ibutton-one-wire/ibutton.html) | [iButton](iButton)<br/>[One-Wire iButton](One-Wire---iButton) |  [iButton](Items-iButton)| iButton interface e.g. Phanderson K256 |
| [Insteon](http://www.insteon.net/) | [Insteon](Insteon) | [Insteon](Items-Insteon)<br/>[Insteon PLM](Items-Insteon_PLM) | 2412S, 2412U, 2413S, and 2413U Insteon Power Line Modems Note: the 2414S and 2414U Power Line Controllers (PLC) are not supported and probably never will be |
| Infra red | | [IR_Item](Items-IR_Item) | |
| Intuitive Circuits | | [Display_osd232](Items-Display_osd232)| OSD-232 on-screen video overlay interface |
| IRTrans | | | IR transmitter/receiver (via xAP) |
| [JDS Stargate](http://www.jdstechnologies.com/stargate.html) | |[Stargate](Items-Stargate)<br/>[Stargate 485](Items-Stargate485)<br/>[Stargate JTelephone](Items-StargateJTelephone) | Powerline, IR, and I/O interface |
| Lynx10-PLC | | [Lynx 10 PLC](Items-Lynx10PLC)<br/>[Marrick](Items-Marrick) | Marrick powerline interface |
| Mini SSC II  | [RC Servos](RcServos) | [Servo_Item](Items-Servo_Item) | serial servo control board |
| [MQTT](https://mqtt.org/) | [mqtt](MQTT-interface) |[MQTT](Items-mqtt) | |
| [MythTV](https://www.mythtv.org/) | | | PVR |
| NCID server | | [CID_Server](Items-CID_Server) | phone |
| NetCallerID | |[Caller_ID](Items-Caller_ID) | Serial Caller ID interface |
| Netstreams Musica | |[Musica](Items-Musica) | Whole-house audio system |
| OWW | | | 1-wire weather station software |
| RCS_HVAC | [RCS_HVAC](RCS_HVAC) |[RCS_Item](Items-RCS_Item)<br/>[RCSs](Items-RCSs)<br/>[RCSsTR40](Items-RCSsTR40) | RCS TR16/TR40/TX15-B/TXB16 thermostats |
| [RedRat](https://www.redrat.co.uk/) | |[RedRat](Items-RedRat)<br/>[X10 RedRat](Items-X10_RedRat) | RedRat2 and RedRat3 IR transmitter/receivers |
| [Robodyssey ESRA](https://www.robodyssey.com/) | | | robot head |
| [RoboSapien](https://wowwee.com/robosapien-x) | | |  robot |
| Serial  |[Serial Port Setup](SerialPortSetup)<br/>[Serial device access](Serial-device-access) | [Serial_Item](Items-Serial_Item)| RS232 and Serial USB to RS232/RS485  |
| SitePlayer | [SitePlayer Telnet](SitePlayer_Telnet)<br/>[SitePlayer](SitePlayer) | | Whole-house audio system |
| [Sonoff Mini](https://sonoff.tech/) | [Sonoff Mini](Sonoff-Mini)<br/>[MQTT-interface](MQTT-interface) | [Mqtt](Items-mqtt)<br/>[Tasmota HTTP Item](Items-Tasmota-HTTP-Item) | [Tasmota](Tasmota) device|
| [SMA SunnyBoy](https://www.sma-uk.com/products/overview.html) | | | Inverter |
| [Tasmota](https://tasmota.github.io/docs/) | [Tasmota](Tasmota)<br/>[MQTT-interface](MQTT-interface)<br/>[DIY Tasmota touchpad wall switch](DIY-Tasmota-touchpad-wall-switch) | [Mqtt](Items-mqtt)<br/>[Tasmota HTTP Item](Items-Tasmota-HTTP-Item) | Open source firmware for ESP8266 devices |
| [Tivo](https://www.tivo.com/) | | [Tivo_Control](Items-Tivo_Control) | PVR |
| TOM10 | | | Temperature monitoring module by GadgetJunkie |
| UIR IR receiver | | | AKA Irman|
| UIRT2 | [USB UIRT](USB-UIRT) | | USB IR transmitter/receiver |
| [Ultimeter 2000](https://www.peetbros.com/shop/item.aspx?itemid=2) | | | Peet Bros. weather station |
| [Universal Powerline Bus](https://en.wikipedia.org/wiki/Universal_powerline_bus) | [UPB](UPB) | |  e.g. [UMC-DB9-W](http://www.simply-automated.com/products/sa_UMC.htm) Powerline Interface Module (RS232)  |
| USB-UIRT | [USB-UIRT](USB-UIRT)| [IR_Item](Items-IR_Item)<br>[Items-UIR](Items-UIR) | IR transmitter/receiver |
| [Velleman K8055](https://www.velleman.eu/products/view/?country=ot&lang=en&id=351346) | [K8055](K8055) | [K8055](Items-K8055) | I/O interface |
| [VIOM](http://www.phaedrusltd.com/acatalog/VIOM.html) | | | I/O modules by Phaedrus Ltd |
| [VSCP](https://en.wikipedia.org/wiki/Very_Simple_Control_Protocol) | [VSCP](VSCP) | | |
| [Weeder Boards](https://homechip.com/collections/serial-boards/weeder) | [WeederBoards](WeederBoards)| [Weeder Light](Items-Weeder_Light) | Homechip Weeder I/O interface |
| [WinAMP](https://en.wikipedia.org/wiki/Winamp) | | [Mp3Player](Items-Mp3Player) | mp3 |
| [X10](https://en.wikipedia.org/wiki/X10_(industry_standard)) | [X10](X10)<br/>[X10 lamp modules and flickering LEDs](X10-lamp-modules-and-flickering-LEDs)<br/>[ubuntuX10](ubuntuX10)<br/>[X10 CM15A](X10-CM15A)<br/>[x10 dimming](x10-dimming)<br/>[Homebuilt X10 signal analyzer](X10-Homebuilt-signal-analyzer)<br/>[Homebuilt X10 Phase Coupler](X10-Phase-Coupler-Homebuilt)<br/>[X10 Signal Path Design](X10-Signal-Path-Design)<br/>[X10 Signal Suckers](X10-Signal-Suckers)<br/>[X10 Reliability](X10Reliability)<br/>[X10RFX10SecRFXCOM](X10RFX10SecRFXCOM) | [Insteon for X10](Insteon-for-X10)<br/>[Lynx 10PLC](Items-Lynx10PLC)<br/>[X10 BX24](Items-X10_BX24)<br/>[X10 CMxx](Items-X10_CMxx)<br/>[X10 Interface](X10_Interface)<br/>[X10 iplcs](X10_iplcs)<br/>[X10 Items](Items-X10_Items)<br/>[X10 JR21A](Items-X10_JR21A)<br/>[X10 MR26](Items-X10_MR26)<br/>[X10 RedRat](Items-X10_RedRat)<br/>[X10 RF](Items-X10_RF)<br/>[X10 RF digimax](Items-X10_RF_digimax)<br/>[X10 RF powerline](Items-X10_RF_powerline)<br/>[X10 RF rfxsensor](Items-X10_RF_rfxsensor)<br/>[X10 RF security](Items-X10_RF_security)<br/>[X10 RF tv remote](Items-X10_RF_tv_remote)<br/>[X10 Scene](Items-X10_Scene)<br/>[X10 W800](Items-X10_W800)<br/>[X10 Wish](Items-X10_Wish)<br/>[xPLX10 Basic](Items-xPL_X10Basic)| Powerline, Wireless and IR. 1-wire sensor transmitter (via rfxcom receiver or W800 RF receiver, RF receiver (AKA W800RF32, W800RF32A, W800RF32AE, W800USB) both US 310Mhz and Europe 433.92Mhz |
| X10 CM11 | [CM11](CM11) | | Powerline interface (CM12 is 220-240V equivalent for Europe, Australia, etc) |
| X10 CM15 | [CM15](/X10-CM15A) | | powerline interface limited support with Neil's linux kernel driver |
| X10 CM17A | | | RF transmitter |
| [xAP](http://xapautomation.org) | [xAP](xAP)<br/>[Using xAP and xPL Displays](Using-xAP-and-xPL-Displays)<br/>[xAP Zoneminder Integration](xAP---Zoneminder-Integration)<br/>[xAP and xPL -Getting-started](xAP-and-xPL---Getting-started) | [OneWire xAP](Items-OneWire_xAP)<br/>[SysDiag xAP](Items-SysDiag_xAP)<br/>[Telephony xAP](Items-Telephony_xAP)<br/>[xAP Items](Items-xAP_Items)<br/>[ZoneMinder xAP](Items-ZoneMinder_xAP) | Display ,speak, CID, and weather clients |
| [XINE](http://xinehq.de/) | | | multimedia |
| [xPL](http://wiki.xplproject.org.uk) | [xPL getting started](xAP-and-xPL---Getting-started) |  Display and CID clients| |
| [XMMS](https://www.xmms.org/) | [Xmms Setup](Xmms-Setup)| | mp3 |
| [YAC](https://www.yac.com/) | | | Telephony client |
| [Z-Wave](https://www.z-wave.com/) | [Z-Wave](Z-Wave) | [ZWave Items](Items-ZWave_Items)<br/>[ZWave_RZC0P](Items-ZWave_RZC0P) | |
| [Zigbee](https://zigbeealliance.org/) | | | e.g. [Plugwise](http://www.plugwise.com/en) USB Zigbee interface and devices (via xPL) | 

