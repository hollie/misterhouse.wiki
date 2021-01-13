# Introduction
MisterHouse is an open source home automation program, written in Perl, it controls devices based on time, web, socket, voice, and serial data. It currently runs on Windows 95/98/NT/2k/XP/10 and on most Unix based platforms, including Linux, Ubuntu, Raspian and Mac OSX. It has a very small footprint and has been implemented on devices as small as a Raspberry PI.
MisterHouse has a Web interface 'out of the box', but has been created to be easily extended and modified by adding Perl code.
MisterHouse has a very active support community who have created interfaces for a very large number of [supported protocols and interfaces](https://github.com/hollie/misterhouse/wiki/Protocols-and-Interfaces)
# News
* These pages are being developed, please let us know what you think
* Following changes with the Amazon Echo, we have revised the [advice for discovering devices](Amazon-Echo-and-Google-Home-Local-Integration-using-MH-native-Hue-Emulation#device-scan-and-multiple-accounts-in-household-echo)
* We have added a page on  [Resilience](Resilience)
* new pages on [Tasmota](Tasmota)
* WIP documents on the new [Logging sub system](Developer-help#logging)
# Getting started with MisterHouse
* [MisterHouse Overview](MisterHouse-Overview)
* [Installation](Installation)
* [Configuration](Configuration)
* [Adding devices](Adding-Items-and-devices)
* [Accessing the web pages](Modern-Web-Interface---IA7)
* [Examples](Example-Code)
* [Developer help](Developer-help)
* [FAQ](FAQ)
# Extending MisterHouse	
Functionality can be added to the core of MisterHouse by adding perl scripts which are 'eval'd at startup time. MisterHouse can be interfaced to other systems by using the web interface.
## MisterHouse Documentation
* [The MisterHouse core and Startup options](Core-and-Startup)
* [Supported hardware interfaces](Protocols-and-Interfaces)
* [Global variables](Global-Variables)
* [Items and their methods](Items-and-methods)
* [The .mht file](MhtFile)
* [Functions](Functions)
* [TK widget functions](Tk-widget-functions)
* [Trigger functions](Trigger-functions)
* [Internet functions](Functions#internet-functions)
* [Companion programs](Companion-programs)
* [Authentication](Web-interface-authentication)
* [Customising the Menu interfaces](Customising-Menus)
* [Customising the Tk Interface](Customising-Tk)
* [Customising the Web Interface](Customising-Web)
* [Voice Recognition (VR) and Text To Speech (TTS)](Voice-Recognition-and-Text-To-Speech)
* [Hooks and noloop](Hooks-and-noloop)
* [Distributed proxies](Distributed-proxies)
* [Best practice, hints and tips](Hints-and-tips)
# Links
Click [here](Articles-and-websites) for articles and websites about MisterHouse.
## Contributing
This is a volunteer project, no money is collected, raised, or paid for any work contributed to this project. In order to survive, MisterHouse relies on the generosity of its users. Please see [here](Project-Governance) for the project governance.

If you use MisterHouse, please consider paying for it by [contributing](Contributing) some of your time to MisterHouse. We realise that not everyone is capable of writing software code, but nearly everyone is capable of contributing user documentation.

So please if you see a mistake or you discover a problem/solution that is not documented here, please let us know.
## Licensing
This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program; if not, write to the Free Software Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston, MA 02110-1301, USA.
