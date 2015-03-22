Statstat is set up to accept data from any smart thermostat, and analyze it. This is possible through a rough plugin structure. To create a plugin for a new thermostat-

* Create a new folder in thermostats/
* Add a file scrape.php to that folder. 
* scrape.php must have a function "getCurrentInfo()" that returns an array of data 
* Add the name of the folder to the /scrape.php file to the $valid_thermostats array
* Set the THERMOSTAT_TYPE to the name of the folder in settings/globals.php

See dbsetup.php for accepted array keys and value types.