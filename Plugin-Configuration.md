# Homebridge Buddy Plugin Configuration

You access the plugin configuraton via the Indigo menu: Plugins→EPS Homebridge Buddy→Configure.  This lets you configure how all HBB servers will find and communicate with Indigo as well as some other global settings.

***

## Log Level

The log level is the level of detail to show in the Indigo console log.  Leaving this at Info is likely all you will ever need but if you find yourself having problems you may want to increase to Debug or Thread Debug so that you can work with the developer to determine the source of your issues.

***

## Homebridge Process Restart Conditions

The checkboxes configure when or if you want HBB to automatically restart the servers under these conditions.

### Server configuration changes
Any change to the Homebridge Indigo server devices will automatically restart Homebridge Indigo.

### Wrapper device changes
If you change the connected server device in a wrapper or alias then Homebridge Indigo will be restarted automatically.

### New monitored objects are added
If you add an Alias or Wrapper device then Homebridge Indigo will automatically restart after you add them.

### Monitored object name/server changes
If you change the connected server of any Wrapper or Alias device or if you change the name of ANY device that is being monitored by a Server Device it will prompt a Homebridge Indigo restart.

### Monitored object is deleted from Indigo
If you delete ANY device that is being referenced or monitored by a Server Device then Homebridge Indigo will automatically restart.

***

## Sprinkler Run/Progress and Zone Run/Progress
How you will use Siri to control a sprinkler or zone as well as how it is reported back in the Indigo device list.  Please not that the integrated sprinkler control is still experimental and may not work as intended.

### Percentage of On
The Indigo device list will show the percentage complete as how much of the original run time has passed. Siri commands will be representative of the percentage of the run time you have defined in your sprinkler and zone devices (i.e., if you provide a 10 minute run time you can tell Siri to "set zone 1 to 50%" and this will run that zone for 5 minutes).

### Percentage of Max
The Indigo device list will show the percentage complete as how much of the Indigo maximum run time has passed. Siri commands will be representative of the percentage of the maximum run time for your zones (i.e., if you configure Indigo for a maximum 90 minute run time you can tell Siri to "set zone 1 to 50%" and this will run that zone for 45 minutes).

### Percentage of 100
This is to simplify how to control your sprinklers via Siri, so telling Siri "set zone 1 to 50%" it will water for 50 minutes while "set zone 8 to 75%" will run your zone for 75 minutes. Note that Indigo will not water for more than 90 minutes, so the last 10% of this cannot be used and will default to 90 minutes if you attempt to exceed Indigo’s maximum run time.

***

## Indigo Server Configuration
This area simply tells Homebridge Indigo where to find the Indigo web server when it needs to pass a Siri command on. Instructions on how to use these fields are outlined in the Homebridge Indigo [installation instructions and documentation](http://forums.indigodomo.com/viewtopic.php?f=191&t=15578).

### Platform

Cannot be edited and is always "Indigo" because that is required by Homebridge-Indigo.

### Protocol

"http" or "https" depending on how you currently reach your Indigo server.  If you aren't quite sure, try opening your browser and entering `http://a.b.c.d:8176/devices/` where a.b.c.d is the IP address you believe your server is on, it should give you a list of your devices.

### Indigo Server IP

Hostname or IP Address of your Indigo web server.

### Indigo Server Port

Port number of your Indigo web server (optional, defaults to "8176" if not specified).

### Indigo Server Path

The path to the root of your Indigo web server (optional, defaults to "" if not specified, only needed if you have a proxy 
in front of your Indigo web server).

### Web Access Username and Password

Username and password to log into Indigo web server, if applicable.