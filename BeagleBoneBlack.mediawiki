=**Misterhouse on the BeagleBone Black**= 
==**Introduction**== 
<span style="line-height: 1.5;">This page describes how to get Misterhouse running on a BeagleBone Black with the standard Debian build. The BeagleBone Black is another Single Board Computer, in many ways, similar to the Raspberry Pi, it has less video capability, but a more powerful chip (reputed to be twice as powerful as the Pi), it certainly feels more powerful for non-video operations, for example the chromium browser is perfectly usable, whereas the browsers on the pi really struggle. On the other hand if you are building an XBMC device you are probably better off with the Pi. On my Misterhouse installation, CPU usage is about half what it is on the Pi. At the time of writing the BeagleBone Black is retailing at about £50 in the UK. To this you will probably need to add a USB hub (it only has one USB socket), SD card(s), Power Supply, USB-Serial adaptor, and a USB Sound card.</span>

<span style="line-height: 1.5;">This page starts by getting everything running on a micro SD card then describes the steps needed to make it work off an NFS file system. </span>

<span style="line-height: 1.5;">Items marked in </span><span style="color: #f70b0b; line-height: 1.5;">red</span><span style="line-height: 1.5;"> below need to be done as root, so you need to do </span><span style="color: #0000ff; font-family: 'Courier New',Courier,monospace; line-height: 1.5;">sudo -s</span><span style="line-height: 1.5;"> first, whereas those in </span><span style="color: #030df4; line-height: 1.5;">blue</span><span style="line-height: 1.5;"> can be done as the default debian user.</span>
This is a work in progress being updated as I solve problems with the build, please be patient.

==Flashing the image onto an SD Card== 
The internal flash drive in the BeagleBone is very small and there is hardly any room to install anything else, especially if you are going to create a lot of log files like Misterhouse does, so its best to get a 4 Gby micro SD card and flash an image onto it and boot from the SD card as described [[@http://beagleboard.org/getting-started#update|here]].

Firstly I created a Debian eMMC flasher image to update the on-board flash, then I repeated the process to create a standard SD based Debian image.
NOTE: After updating the on-board flash image, the SD based image should boot automatically without holding the boot button as in the instructions.

Things WILL GO WRONG during your install so its a good idea to take an image backup of your micro SD card at regular intervals using the Windows Disk Imager or whatever else you used to create your micro SD card.
NOTE: remember to press the READ key when making a backup.

==Change the passwords== 
The default password from the images above for the debian user is temppwd, and the root password is blank, use <span style="color: #f70606; font-family: 'Courier New',Courier,monospace;">passwd</span> to change them.

==Extending the Disk image on your SD card== 
The standard Debian image is only 2 Gby so you need to extend it to get access to the rest of the space on your card as described [[@http://elinux.org/Beagleboard:Expanding_File_System_Partition_On_A_microSD|here]].

<span style="font-size: 1.3em; line-height: 1.5;">**Changing to Static IP address**</span>
By default the BeagleBone uses DHCP and briefly flashes the IP address on the screen during boot. Here is how to change it to use a static address with wired Ethernet so you can easily use services like the web server and ssh to connect to your BeagleBone, I've not tried to use a USB WiFi card.

Start by editing <span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">/etc/network/interfaces</span> as root;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /etc/network/interfaces</span>
Then add your address, netmask and gateway below the eth0 interface - remember to un-comment it first - it should look something like this;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">iface eth0 inet static</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> address 192.168.10.47</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> netmask 255.255.255.0</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> gateway 192.168.10.1</span>

NOTE: If you are using wired Ethernet with a fixed IP address you should comment out the USB0 interface as it seems to interfere with eth0 on startup.
Next edit <span style="font-family: 'Courier New',Courier,monospace;">resolv.conf</span> to add the address of your nameserver, which is often the same as your gateway e.g.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; line-height: 1.5;">nano /etc/resolv.conf</span>
and add this line.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nameserver 192.168.10.1</span>

Reboot and test the network; <span style="color: #0000ff;">ifconfig -a</span> will show your network parameters.

=Disable default services= 
By default the Beaglebone will start apache and a DHCP server. To disable these run the following;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">update-rc.d apache2 disable</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">update-rc.d udhcpd disable</span>

==Update all debian packages== 
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">apt-get update</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">apt-get upgrade</span>

==Audio output== 
The BeagleBone does not have an analogue audio out, by default it only uses the HDMI to the TV for audio, so to connect an amp or headphones you will need to get a USB sound card. here are the steps you need to do to get this working. I've not attempted to get audio input working.
Install the audio packages that are needed
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">apt-get install alsa-base alsa-utils flite</span>

<span style="line-height: 1.5;">Insert the USB card, reboot, then check that the BeagleBone can see the USB Sound Card;</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">aplay -L</span>

You should see something that contains;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">..... </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">default:CARD=Device</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> USB PnP Sound Device, </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> USB Audio Default Audio Device </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">.....</span>

Next do a speaker test with the following;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">speaker-test -D default:Device</span>

You should hear white noise from a headset or speakers connected to the USB sound card, be sure to replace the value after -D with a device from the output of your own<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> aplay -L</span> results. Check the volume with the following command: NOTE the BeagleBone will probably set your USB to Audio Card 1;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">alsamixer -c 1</span>

Note the 1 refers to the Audio card number and by default flite looks for card 0 so next you need to configure alsa to look for card 1 as follows;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">nano /home/debian/.asoundrc</span>
<span style="line-height: 1.5;">Create a file that contains;</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">defaults.pcm.card 1</span>

Now you can test flite and aplay;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">flite -t "hello world"</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">aplay /home/debian/mh/mh/sounds/sound_beep1.wav</span>

If this does not work (and mine does) try with HDMI disabled, this of course means that you can only access your BeagleBone via ssh from then on.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /boot/uboot/uEnv.txt</span>
Remove the comment from the line after where it says<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> ##Disable HDMI</span> so it looks like this
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">##Disable HDMI </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">cape_disable=capemgr.disable_partno=BB-BONELT-HDMI,BB-BONELT-HDMIN</span>

<span style="line-height: 1.5;">Reboot and repeat the tests above</span>
NOTE: I initially used a £ 2.30 card from ebay and the sound quality was awful. I've just bought a more expensive Creative one and it is really good.
==Set locale and time== 
Edit <span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">/etc/locale.gen</span> and un-comment the locale you need and comment out the US one if you don't live there. I live in the UK so its en_GB.UTF8.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /etc/locale.gen</span>
Then run
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">/usr/sbin/locale-gen</span>

See [[@http://derekmolloy.ie/automatically-setting-the-beaglebone-black-time-using-ntp/|this link]] regarding setting the time. In the UK I do the following;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /etc/ntp.conf</span>
and add;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">server 0.uk.pool.ntp.org</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">server 1.uk.pool.ntp.org</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">server 2.uk.pool.ntp.org</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">server 3.uk.pool.ntp.org</span>

<span class="crayon-p" style="font-family: inherit; font-size: inherit;">Now link your localtime file - the next lines show how to do it for me in London</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">rm /etc/localtime</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">ln -s /usr/share/zoneinfo/Europe/London /etc/localtime</span>

==<span style="color: #050505; font-family: Arial,Helvetica,sans-serif;">Install additional packages for Misterhouse</span>== 
<span style="color: #050505; font-family: Arial,Helvetica,sans-serif;">Misterhouse needs a number of packages to be installed, I've added a few more that I find useful (like locate).</span>
If you use a database you will have to install that too at this time (I don't so I've not tested that at all).

<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">apt-get install unzip telnet libgd2-xpm-dev libdb-dev</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> apt-get install tk-dev ntp libgd-graph-perl libio-compress-perl</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> apt-get install libgd-gd2-perl locate </span>

==<span style="color: #020202; font-family: Arial,Helvetica,sans-serif;">Install required perl modules</span>== 
A normal install of Tk fails during the tests, so you have to <span style="color: #ff0000;">force install</span> it. It seems to work, but I've not tested it extensively as I don't use Tk, if you don't either I would suggest you skip installing the 2 Tk modules and set tk=0 in you mh.ini file.

<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">perl -MCPAN -e shell</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">force install Tk</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install Tk::JPEG</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install DB_File</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install Term::ReadKey</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install Time::HiRes</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install Audio::Mixer</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> force install GD</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install Text::LevenshteinXS</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install Device::SerialPort</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> install DBI</span> (if you want to interface to a database server)
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">install DBD::mysql</span> (if you want to interface with a mysql server)
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">install Email::Send::Gmail</span> (if you want to use a gmail server to send mail)
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">exit</span>

==Get Misterhouse== 
This is how to get the latest code as of July 2014. I use the following directory structure;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/mh/...</span> (My code, data etc.)
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/mh/mh/...</span> (The Misterhouse distribution).
Here is how I set this up
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">cd /home/debian</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> mkdir mh</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> cd mh</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> wget https://api.github.com/repos/hollie/misterhouse/zipball/v3.1</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> unzip -aU v3.1</span>

I then rename the home directory of this to mh as follows so the root directory of Misterhouse becomes <span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/mh/mh.</span>

<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">cd /home/debian/mh</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> mv hollie-misterhouse-v3.1-0-g24b71a5 mh</span>

There is a SerialPort.pm in the Misterhouse distribution that does not work on Beaglebone Black, so you need to rename it as follows so that perl uses the correct one you installed above;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">cd /home/debian/mh/mh/lib/site/Device</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> mv SerialPort.pm SerialPort.pm.old</span>

==Check .ini parameters and start testing== 

My mh.ini is <span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/mh/mh.ggb.ini</span> in the following examples.

Check that you have the following in your mh.ini file.

<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># Misterhouse ini file saved in mh.ggb.ini</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># CM11 port</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">cm11_port=/dev/ttyUSB0</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> x10_errata=1</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># The default Apache install opens on the same port as mh, I disable</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># apache, but for testing I also change the http port in mh.ggb.ini</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">http_port = 8077</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># Set up flite for TTV</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">voice_text = flite</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> voice_text_flite = /usr/bin/flite</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> voice_text = flite</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> voice_names = male=>male1, mike=>male1, sam=>male2, elder_male => male3, mary=> female</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># and the sound player</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">sound_program=aplay</span>

<span style="line-height: 1.5;">Next you need to set up the .ini environment variable e.g.</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">export mh_parms=/home/debian/mh/mh.ggb.ini</span>
Now you are ready to test Misterhouse.
If you don't set up the environment variable to point to your own mh.ini file it may fail if you also did not disable Apache because of the conflict on the port number.

The following will then start Misterhouse.
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">cd /home/debian/mh/mh/bin</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> ./mhl</span>
If that works, you are ready to set up the environment to run it automatically when the system boots and customising it to your home.

==Automatic startup== 
Create a script to start mh as follows;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">sudo -s</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">mkdir /opt/misterhouse</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">chown debian /opt/misterhouse</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">exit</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace; line-height: 1.5;">nano /opt/misterhouse/mh.sh</span>
This should contain;

<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">#!/bin/sh </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># this is the script that starts misterhouse on startup, it lives in /opt/misterhouse </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># make sure the next line points to YOUR .ini file, not mine </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">export mh_parms=/home/debian/mh/mh.ggb.ini </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># The next line starts mh </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/mh/mh/bin/mh > /opt/misterhouse/mh.log 2>&1 &</span>


This should be made executable;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">chmod +x /opt/misterhouse/mh.sh</span>
Now create the start/stop script.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /etc/init.d/mh</span>

This should contain;

<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">#! /bin/sh </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">### BEGIN INIT INFO </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Provides: mh </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Required-Start: $syslog </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Required-Stop: $syslog </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Default-Start: 2 3 4 5 </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Default-Stop: 0 1 6 </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Short-Description: mh server </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Description: </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Starts and stops misterhouse snd lives in /etc/init.d/mh </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">### END INIT INFO </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Misterhouse automatically generates a PID file here: </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># you may need to change this location </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">PID=/home/debian/mh/GGBdata/mh.pid </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Use this command to start the proxy </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># this just calls the other script that does the real work </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">DAEMON=/opt/misterhouse/mh.sh </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># routines to start and stop Misterhouse </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Start mh </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">start(){ </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> echo "Starting Misterhouse" </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> /sbin/start-stop-daemon --start --background --quiet --chuid debian --exec $DAEMON echo "" </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">} </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># Stop mh </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">stop(){ </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> echo "Stopping Misterhouse" </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> /sbin/start-stop-daemon --stop --quiet --pidfile $PID </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">} </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"># deal with the command line variables </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">case "$1" in </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> start) start ;; </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> stop) stop ;; </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> restart) stop sleep 5 start ;; </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> *) </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> # invalid command, so display the usage options. </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> echo "Usage: /etc/init.d/mh {start|stop|restart}" </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;"> exit 1 ;; </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">esac </span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">exit 0</span>

Change permissions to make it executable.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">chmod +x /etc/init.d/mh</span>

Test this with <span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">/etc/init.d/mh start</span> and <span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">/etc/init.d/mh stop</span>

Next make this run at startup with the following command;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">update-rc.d mh defaults</span>

==Make life easier with some aliases and cosmetics== 
Please note that you may need to adapt these to your file locations.
===First aliases=== 
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">nano /home/debian/.bash_aliases</span>

I find the following useful;
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">alias mh=/opt/misterhouse/mh</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> alias mhstart='sudo /etc/init.d/mh start'</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> alias mhrestart='sudo /etc/init.d/mh restart'</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> alias mhstop='sudo /etc/init.d/mh stop'</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> alias taillog='tail -f /home/debian/mh/GGBdata/logs/print.log'</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> alias tel='telnet localhost 1234'</span>
===Now cosmetics=== 
My installation had <span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/Desktop</span> owned by root so I could not add items to the desktop by right clicking on them from the task bar, simple fix is;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">chown debian /home/debian/Desktop</span>

==Watchdogs== 

I have 2 watchdogs, one to restart Misterhouse in case it crashes and the system one to reboot the whole machine.
The Misterhouse watchdog is implemented by having a routine that writes to <span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/home/debian/mh/GGBdata/watchdog</span> every minute.
This crontab script is also run every minute to check if the file has been updated within the last 3 minutes, if not it restarts Misterhouse.
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">#!/bin/sh </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># script run by crontab every minute </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">WATCHDOGFILE=/home/debian/mh/GGBdata/watchdog </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"># if WATCHDOGFILE hasn't been touched in 180 seconds, restart MisterHouse </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">MAXDIFFERENCE=180 </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">watchdog=`stat --format=%Y $WATCHDOGFILE`; </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">now=`date +%s`;</span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> difference=$(( $now - $watchdog)) </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">if [ $difference -gt $MAXDIFFERENCE ]; then </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> echo "Misterhouse needs restart" </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;"> /etc/init.d/mh restart </span>
<span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">fi</span>

For instructions on how to use the Beaglebone internal watchdog see [[http://beaglebone.cameon.net/home/watchdog-timer|this link]].
I'm planning to use the same script as above to write to <span style="color: #0000ff; font-family: 'Courier New',Courier,monospace;">/dev/watchdog</span> at least once per minute, if this write does not occur, the device should reboot. NOTE: I've implemented this but note yet tested it.

==Move to NFS file system== 
<span style="line-height: 1.5;">The aim here is to still boot from the SD card, but to mount the root file system from an NFS server so all subsequent disk IO is on the server thus we have flexibility to make backups and don't wear out the SD card, it also should be a bit quicker. There are several comments on the web about how to do this, but many rely on non-standard distributions and are often incompatible with the current release I'm indebted to these contributors for help in getting this to run. The method below is based on the standard distribution available from the BeagleBoard web site. </span>

First set up a NFS shared drive, how to do this varies depends on the device you are going to use. I use a Synology NAS and its very straightforward through its web interface, there are plenty of pages on the web for other platforms.

The IP address of my NFS server is 192.68.10.35 and the share on it is located at /home/bone. The fixed IP address of my BeagleBone is 192.168.10.47.

Next install the packages on your Beaglebone to NFS mount your drive and do a test mount.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">apt-get install nfs-common portmap</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">mkdir /mnt/nfs</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">chmod 777 /mnt/nfs</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">mount -o nfsvers=3 192.168.10.35:/home/bone /mnt/nfs</span>

Clean up after cpan as it creates lots of temporary files that you don't need any more.
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; line-height: 1.5;">rm -rf /root/.cpan/build/*</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">rm -rf /root/.cpan/sources/authors/id</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">rm -rf /root/.cpan/cpan_sqlite_log</span>

If you haven't done so before, now is a really important time to make an image backup of your SD card, as things are very likely to go wrong.

<span style="line-height: 1.5;">Now copy over everything to the NFS disk - a bit overkill I know, but you should have plenty of space on your hard drive.</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">cp -axv /. /mnt/nfs/.</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">cp -axv /dev/. /mnt/nfs/dev/.</span>
This takes AGES, it is much quicker if you can mount your micro SD card on the same machine as the NFS share and copy the contents of the <span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">rootfs</span> folder from there as root rather than over the network.

Next edit the fstab on your NFS disk
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /mnt/fstab/etc/fstab</span>
And add the new root partition and comment out the old one.
<span style="color: #ff0000; font-family: 'courier new',monospace;">/dev/nfs / nfs defaults 0 0</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; line-height: 1.5;">#/dev/mmcblk0p2 / ext4 noatime,errors=remount-ro 0 1</span>

Next backup your uEnv.txt file
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">cp /boot/uboot/uEnv.txt /boot/uboot/uEnv_SDBoot.txt</span>
Then edit it;
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">nano /boot/uboot/uEnv.txt</span>
<span style="color: #222222; font-family: Arial,Helvetica,sans-serif; line-height: 1.5;">Add the following lines - changed to match your configuration</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">serverip=192.168.10.35</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">ipaddr=192.168.10.47</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">hostname=MH_bbb</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">netmask=255.255.255.0</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">gateway=192.168.10.1</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">nfsdevice=eth0:off</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">nfsopts=vers=3</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">rootpath=/home/bone</span>

<span style="color: #222222; display: block; font-family: Arial,Helvetica,sans-serif; vertical-align: baseline;">comment out the line that starts mmcargs as follows;</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">#mmcargs=setenv bootargs</span>

<span style="color: #222222; display: block; font-family: Arial,Helvetica,sans-serif; vertical-align: baseline;">add a new netargs line - note all on one line, not broken as here</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 10px;">netargs=setenv bootargs console=${console} ${optargs} ${cape_disable} ${cape_enable} ${kms_force_mode} root=/dev/nfs nfsroot=${serverip}:${rootpath} ip=${ipaddr}:${serverip}:${gateway}:${netmask}:${hostname}:${nfsdevice}</span>

<span style="color: #222222; display: block; font-family: Arial,Helvetica,sans-serif; vertical-align: baseline;">and finally replace the uenvcmd with this;</span>
<span style="color: #ff0000; font-family: 'courier new',monospace; line-height: 1.5;">uenvcmd=run loadfiles; run netargs; bootz ${loadaddr} ${initrd_addr}:${initrd_size} ${fdtaddr}</span>

<span style="line-height: 1.5;">My uEnv.txt looks like this;</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">##Enable systemd</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">systemd=quiet init=/lib/systemd/systemd</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">##note: the eMMC flasher script relies on the next line</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">mmcroot=/dev/mmcblk0p2 ro</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">mmcrootfstype=ext4 rootwait fixrtc</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">##These are needed to be compliant with Angstrom's 2013.06.20 u-boot.</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">console=ttyO0,115200n8</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">kernel_file=zImage</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">initrd_file=initrd.img</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">loadaddr=0x82000000</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">initrd_addr=0x88080000</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">fdtaddr=0x88000000</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">initrd_high=0xffffffff</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">fdt_high=0xffffffff</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">## nfs paramters - edit to match your network and nfs location</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">serverip=192.168.10.35</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">ipaddr=192.168.10.47</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">hostname=MH_bbb</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">netmask=255.255.255.0</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">gateway=192.168.10.1</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">nfsdevice=eth0:off</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">nfsopts=vers=3</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">rootpath=/home/bone</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">loadkernel=load mmc ${mmcdev}:${mmcpart} ${loadaddr} ${kernel_file}</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">loadinitrd=load mmc ${mmcdev}:${mmcpart} ${initrd_addr} ${initrd_file}; setenv initrd_size ${filesize}</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">loadfdt=load mmc ${mmcdev}:${mmcpart} ${fdtaddr} /dtbs/${fdtfile}</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">loadfiles=run loadkernel; run loadinitrd; run loadfdt</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">#mmcargs=setenv bootargs console=tty0 console=${console} ${optargs} ${cape_disable} ${cape_enable} ${kms_force_mode} root=${mmcroot} rootfstype=${mmcrootfstype} ${systemd}</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">netargs=setenv bootargs console=${console} ${optargs} ${cape_disable} ${cape_enable} ${kms_force_mode} root=/dev/nfs nfsroot=${serverip}:${rootpath} ip=${ipaddr}:${serverip}:${gateway}:${netmask}:${hostname}:${nfsdevice}</span>
<span style="color: #ff0000; font-family: 'Courier New',Courier,monospace; font-size: 80%;">uenvcmd=run loadfiles; run netargs; bootz ${loadaddr} ${initrd_addr}:${initrd_size} ${fdtaddr}</span>

Now you can reboot and it will load from the hard disk.
Test by doing a <span style="color: #ff0000; font-family: 'Courier New',Courier,monospace;">df</span> and see the extra disk space.
I found debugging this much easier with a serial console as described [[@http://dave.cheney.net/2013/09/22/two-point-five-ways-to-access-the-serial-console-on-your-beaglebone-black|here]]. NOTE: Do not connect the red wire and the black wire should be nearest the power/ethernet sockets with my cable.
NOTE: You can then just use a small 2G micro sd card with this uEnv.txt for booting as everything else will be on the NFS server.