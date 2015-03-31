# Testing it out

Get the master branch from hollie/misterhouse.git, start MisterHouse and navigate to ```http://<ip>/IA7/```

# Make IA7 the default web interface

To enable IA7 as a default, put the following in your MH.ini

`ia7_enable=all|mobile`

` mobile - if using an iPhone or android, open the IA7 interface by default. Since MH doesn't have a good mobile interface, this might be a good option for some `   
` all - enable mobile and if the browser is 'modern' then by default go to IA7. `

# Features
- dynamically updating print and speak logs
- buttons change color and state dynamically and in real time
- If you want to set an object to one of the less common states, press the gear button on the states modal dialog box. All the possible states will be displayed.
- MH is now a webapp on an iPad! create a shortcut on the home screen, and if MH/IA7 is launched from that location it should start full screen.

# Customization

The IA7 interface uses the file ```collections.json``` to determine the structure of the web pages.

If you want to customize the interface, then you need to copy the ```collections.json``` file found in the ```data/web/``` folder of the MisterHouse installation directory to your local ```data/web``` directory. This way you don't loose your custom interface when updating MisterHouse to a new version in the future.

The file ```collections.json``` should be somewhat self explanatory;
* "name" : "text",   This is the text that is displayed on the button
* "icon" : "fa-<icon>" or "wi-<icon>",  fa = font-awesome, can be found here. http://fortawesome.github.io/Font-Awesome/icons/  wi = weather-icons, can be found here. http://erikflowers.github.io/weather-icons/
* "mode" : "advanced",   This hides elements from the general display. To view, click the upper right gear, and select 'advanced' mode. 'Simple' mode hides them again
* "link" / "external" / "iframe" : link = an ia7 page, external = redirects the browser to an external page, iframe = attempts to load the external content in a frame with ia7 navigation

Each entity needs its own ID number. pretty much all of them could be reused / repurposed, with the following exceptions:

* 0 : This is the root
* 500:  This collection ID is used to populate the buttons in the gear display. Useful to consolidate all the settings.
* 600:  This entity controls where the 'checking' button is linked to. the checking button will reflect whatever state a MH object called ia7_status is set to.

To create 'mixed content' look at sample.shtml in the MisterHouse directory. Future enhancements, be nice to just specify <button entity="MH object name"> and not worry about the formatting. 