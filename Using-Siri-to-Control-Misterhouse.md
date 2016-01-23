Using Siri to control Misterhouse has a very high cool factor. 

Thanks to some excellent work by one of our esteemed Misterhouse contributors hplato, this is now reasonably easy to do.

It's accomplished by using a lightweight nodeJS server aptly named [Homebridge](https://www.npmjs.com/package/homebridge) that presents itself over the network as a controllable 'accessory' to the [Homekit](https://www.apple.com/ios/homekit/) feature on your iOS device. To get this working follow these steps:

Step 1.  
Follow the installation instructions for the Homebridge server [here](https://www.npmjs.com/package/homebridge) until you get to where typing 'homebridge' at the command prompt gives you:

$ homebridge  
No plugins found. See the README for information on installing plugins.

Step 2.  
From here you will want to install a homebridge-legacy-plugins repository.

Once you have Homebridge up and running the next step is to provide it with a configuration file that tells Homebridge about your Misterhouse objects.
