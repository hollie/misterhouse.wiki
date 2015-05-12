[[toc]]
=File= 
xbmc_notification.pl
=Description= 
Send notifications to XBMC

=Usage= 
Add the following to your mh.ini

xbmc_notify_address=<Web address or FQDN of your XBMC installation>
xbmc_notify_port=<Web port of your XBMC installation (Defaults to 8080 if unset)>

=Notes= 
If notifications are not being received by XBMC, ensure it's listening on 8080.
My XBMC install was listening on 80

----

[[image:xbmc_mh_notification.png]]


The following have been commited to the git repo

**Modifications to send all speech events to xbmc**

Add the following entries to your mh.ini

I've added additional config items to give more control over how the notifications are displayed.

<span style="color: #ff0000;">xbmc_timeout=5000 </span><span style="color: #000000;">(amount of time to display message on screen -- in milliseconds)</span>
<span style="color: #ff0000;">xbmc_title=MisterHouse</span>
<span style="color: #ff0000;">xbmc_image=http://192.168.1.5/ia5/mh.png </span><span style="color: #000000;">(Image to display next to message.. I copied </span>favicon.ico<span style="color: #000000;">)</span>

Added the following

<span style="color: #0000ff;">#Tell MH to call our routine each time something is spoken</span>
<span style="color: #0000ff;">&Speak_pre_add_hook(\&xbmc_yac,1) if $Reload;</span>
<span style="color: #0000ff;">$v_xbmc_yac_test = new Voice_Cmd('Test XBMC yac connection', undef, 1);</span>
<span style="color: #0000ff;">if ($state = said $v_xbmc_yac_test) {</span>
<span style="color: #0000ff;"> &xbmc_yac(text=>"This is a test from misterhouse to XBMC");</span>
<span style="color: #0000ff;">}</span>

<span style="color: #0000ff;">sub xbmc_yac() {</span>
<span style="color: #0000ff;"> my %parms = @_;</span>
<span style="color: #0000ff;"> print "XBMC message sent";</span>
<span style="color: #0000ff;"> print "----------------";</span>
<span style="color: #0000ff;"> display_xbmcosd("$config_parms{xbmc_title}", "$parms{text}", $config_parms{xbmc_timeout}, "$config_parms{xbmc_image}");</span>
<span style="color: #0000ff;"> return;</span>
<span style="color: #0000ff;">}</span>


----

Changed the following:
<span style="color: #ff0000;"> display_xbmcosd("System Restarted", "Misterhouse has been restarted");</span>
<span style="color: #0000ff;"> display_xbmcosd("$config_parms{xbmc_title}", "Misterhouse has been restarted", $config_parms{xbmc_timeout}, "$config_parms{xbmc_image}");</span>


<span style="color: #ff0000;"> display_xbmcosd("Test Notification", "This is a test notification!!");</span>
<span style="color: #0000ff;"> display_xbmcosd("$config_parms{xbmc_title}", "This is a test notification!!", $config_parms{xbmc_timeout}, "$config_parms{xbmc_image}");</span>

<span style="color: #ff0000;"> my ($title, $text) = @_;</span>
<span style="color: #0000ff;"> my ($title, $text, $timeOut, $image) = @_;</span>

<span style="color: #ff0000;"> my $url = 'http://' .$config_parms{xbmc_notify_address}.':'.$config_parms{xbmc_notify_port}.'/jsonrpc?request={"jsonrpc":"2.0","method":"GUI.ShowNotification","params":{"title":"'.$title.'","message":"'.$text.'"},"id":1}';//</span>
<span style="color: #0000ff;"> my $url = 'http:' .$config_parms{xbmc_notify_address}.':'.$config_parms{xbmc_notify_port}.'/jsonrpc?request={"jsonrpc":"2.0","method":"GUI.ShowNotification","params":{"title":"'.$title.'" , "message":"'.$text.'" , "displaytime":'.$timeOut.' , "image":"'.$image.'" },"id":1}';</span>