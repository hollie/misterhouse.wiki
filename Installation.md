There are specific installation notes for some platforms on the pages in the table below, however this page is intended to give the reader an overview of the steps involved and to help when things go wrong.

| Platform | Installation notes |
|----------|--------------------|
| Raspberry Pi | [Raspberry Pi](https://github.com/hollie/misterhouse/wiki/Raspberry-Pi) |
| Windows | [Active state perl install](https://github.com/hollie/misterhouse/wiki/WindowsPerl5.12) |
| Ubuntu | [Ubuntu](https://github.com/hollie/misterhouse/wiki/MisterhouseOnUbuntu) |
| BeagleBone Black | [BeagleBone Black](https://github.com/hollie/misterhouse/wiki/BeagleBoneBlack) |
| Embedded devices | [NSLU2 and Linksys WRT160NL](https://github.com/hollie/misterhouse/wiki/Embedded) |
| Sheeva plug | [Sheeva plug](https://github.com/hollie/misterhouse/wiki/MisterPlug) |


# Overview of installation
The following steps are needed to install MisterHouse:
* [Get MisterHouse and install perl](#getting-misterhouse)
* [Set up directory structure](#recommended-misterhouse-directory-structure)
* [Run MisterHouse for the first time](#run-misterhouse-for-the-first-time)
* [Check for missing perl modules](#check-for-missing-perl-modules)
* [Take a look around](#take-a-look-around)
* [Add your devices](#adding-your-first-devices)
* [Add your perl code](#add-your-code)
* [Post install steps](#post-install-steps)

# Getting MisterHouse
The MisterHouse code base is maintained in the git repository that accompanies this wiki. You have the option to either download a release version or to checkout a version from the git repository. The option you choose depends on your goal: if you want just to download a file and to get started, you can download a release. On the other hand, if you want to be able to easily apply changes made by other developers, checking out the git repository is the way to go.

Whatever option you choose, the idea is to install the MisterHouse main code in a subfolder that is separated from your local code and settings. The reason to do so is that it is then easy to replace MisterHouse with a newer version without losing your local modifications.

* To download a release version, head [here](https://github.com/hollie/misterhouse) and clone the repo or download the [stable zipfile](https://github.com/hollie/misterhouse/archive/stable.zip)
* To download the latest unstable development version get this [zip archive](https://github.com/hollie/misterhouse/archive/master.zip)
* To clone the git repository, see the documentation [here](Contributing#wiki-user_access)
* To co-operate on the source code as a developer, see [here](Contributing#wiki-developer_access)

Finally check you have perl working with `perl -version` if this fails, or the version os older than 5.8, you will need to install perl for your environment.  ActiveState has been tested on Windows with MisterhHouse.

# Recommended MisterHouse directory structure

_Note: the instructions below are the opinion of a single user. Other 'intro' articles on getting started with MisterHouse exist and are linked to [at the bottom of this page](#References)._

The idea is to create a folder that can keep your local settings, and a folder that contains the MisterHouse base code. You already got a copy of that code from the previous step. Now, how to setup the system:

* create the folder that will contain all Misterhouse code and custom settings, e.g. 'mrhouse'
* cd into the folder
* create a subfolder called 'misterhouse' and copy the content of the tgz file into it, or perform a `git clone` as described above.
* create a folder called 'local'. This folder will contain your settings.
* create a folder called 'data' and a folder called 'code' under local. Those folders will be used to store data and code for running MisterHouse.

The directory structure is now:
```
  mrhouse
   +-> misterhouse
   +-> local
        +-> code
        +-> data
```

Create a file called 'mh.private.ini' in the folder 'local'. This file will contain your custom settings to control certain settings of misterhouse.
 
A basic initial version of the `mh.private.ini` file should look like this:
```
code_dir=$Pgm_Root/../local/code
data_dir=$Pgm_Root/../local/data
gd=0
tk=0
```

# Run MisterHouse for the first time
### Unix systems
Create in the mrhouse folder a script file with this content:
```
export mh_parms=<absolute path to>/mrhouse/local/mh.private.ini
cd misterhouse/bin
./mhl
```
### Windows
open a `cmd` window and navigate to where you pit the Misterhouse `bin` directory and run `mh.bat`, this will call `mhe.exe` if it exists or `perl mh` if not. 

These script do the following: they tell MisterHouse where to find your custom settings, and then start the MisterHouse program.

If all goes well, you should be able to navigate to the web interface on `http://youripaddress:yourport' substituting the IP address of your MisterHouse machine for `youripaddress` and the port you set in your 'mh.private.ini' or 80.

# Check for missing perl modules

If you get an error like `Can't locate Net/MQTT/Constants.pm in @INC (you may need to install the Net::MQTT::Constants module)` This means you need to install the missing perl module e.g. `ppm install Net::MQTT::Constants` or `sudo cpan install Net::MQTT::Constants` 

You need to have installed all of the required modules before MisterHouse will start properly.

# Take a look around
Navigate your browser to `http://youripaddress:yourport' and see the default functionality.  The default setup runs only a few core scripts from `code/common` directory (listed in `data_dir/code_select.txt`). You can use the `http://youripaddress:yourport/bin/code_select.pl` menu or default web page -> MrHouse Home -> Setup MrHouse -> Common Code Activation to select other standard code files you want to run.

To quickly test many of the code files, run:
```
  mh -code_select code_select_test.txt
```
To use less memory and cpu, or if you get graphics related errors, you can run without the tk local gui inteface with: `mh -tk 0`

Also try `telnet localhost 1234` and type one of the commands you saw on the web interface (e.g. say something mean from code/common/goofy.pl).

# Adding your first devices
Devices are added in your `items.mht` file which is placed in the `code_dir` that you defined in your `mh.private.ini` file as described above.
Please visit the [Items and methods](https://github.com/hollie/misterhouse/wiki/Items-and-methods) page to see how to define your devices to MisterHouse.

# Post Install steps
The following steps may need to be done after you've got the basics working;
* Install a [speech engine](https://github.com/hollie/misterhouse/wiki/Speech-engines)
* Make it [Automatically run after boot](https://github.com/hollie/misterhouse/wiki/Automatically-run-after-boot)
* Develop a [backup strategy](https://github.com/hollie/misterhouse/wiki/Backups)
* Implement a [Watchdog](https://github.com/hollie/misterhouse/wiki/WatchDog). Note these instructions are for unix systems.

# Add your code
Create your perl code in the `code_dir` that you defined in your `mh.private.ini`. Its a good idea now to look at the distributed `code_dir\bin\mh.ini` file to see if there are any parameters you wish to override, e.g.;
```perl
data_dir               = /home/pi/mh/mydata
password_allow_clients = 127\.0\.0\.1,192\.168\.100\..+
password_protect       = all
tk                     = 0
http_port              = 8088
latitude               = 52
longitude              = 1
time_zone              = 0
time_format            = 24
date_format            = ddmmyyyy
time_format_log        = 12
default_temp           = Celsius
speak_engine           = festival
voice_text             = festival
voice_text_festival    = /usr/bin/festival
festival_host          = localhost
festival_port          = 1314
speak_volume           = 90
speak_voice            = us1_mbrola
sound_program          = omxplayer
sound_error            = error.wav
sound_reload           = hello.wav
```
When you restart MisterHouse, these new parameters will be loaded and it will attempt to eval your code to create `$data_dir\mh_temp.user_code`. If it detects an error and you cannot see where it is happening, the line numbers of the error refer to `$data_dir\mh_temp.user_code`.

# If things go wrong

This article is a short overview of how to get MisterHouse up and running. If you want to get the details of it, info can be found [here](http://misterhouse.sourceforge.net/install.html#mister_house_install_instructions). Also, if you get stuck, you can ask the friendly people at the [mailing list](http://sourceforge.net/mail/?group_id=1365) for help.

# <a name="References"></a>References to other documentation

[Quickstart guide of Marc Merlin](https://web.archive.org/web/20130128093415/http://misterhouse.wikispaces.com/Insteon).

[Install instructions sourceforge](http://misterhouse.sourceforge.net/install.html#coding_your_own_events)

[Getting to know MisterHouse by Gordon Meyer](http://misterhouse.sourceforge.net/get_to_know_mh.html)
