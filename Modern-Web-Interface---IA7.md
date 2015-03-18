To enable IA7, put the following in your MH.ini

`ia7_enable=all|mobile`

` mobile - if using an iPhone or android, open the IA7 interface by default.  `   
` all - enable mobile and if the browser is 'modern' then by default go to IA7. `

copy the data/collections.json and put it in your local data directory.
collections.json should be somewhat self explanatory, with two exceptions
     "mode" : "advanced",   This hides elements from the general display. To view, click the upper right gear, and select 'advanced' mode. 'Simple' mode hides them again
     500:  This collection ID is used to populate the buttons in the gear display. Useful to consolidate all the settings.

To create 'mixed content' look at sample.shtml in the house directory. Future enhancements, be nice to just specify <button entity="MH object name"> and not worry about the formatting. 

Features
- dynamically updating print and speak logs
- buttons change color and state dynamically and in real time
- If you want to set an object to one of the less common states, press the gear button on the states modal dialog box. All the possible states will be displayed.