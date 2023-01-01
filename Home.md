# Before you start
Read this guide through and understand what's going on.

If in doubt, read it again. Ask questions in the Community. Hopefully other people can lend a hand. 

If still in doubt. Consider asking a friend, or stopping before you get too deep :)

# Disclaimer
The developers & maintainers of this guide accept no responsibility for any damage, problems or issues that arise with your Growatt systems as a result of its use.

This example references functions from an open source library that allows you to modify the configuration of your plant & inverter, which carries the ability to set values outside of normal operating parameters, therefore, settings should only be modified if you understand the consequences.

To the best of our knowledge only the settings functions perform modifications to your system and all other operations are read only. Regardless of the operation:

> :warning: The library is used entirely at your own risk.

# Remarks
* This is a TEMPORARY approach to controlling your inverter. The API is frequently changing and may break at any point.
* Be prepared to tinker - this is just a guide to get some basic commands sent and received from the growatt servers
* Getting all of this to work is complicated and may not be applicable to your inverter. The inverter used in these examples is a hybrid (SPH or mix) inverter. There are many parts to configure
* The GrowattServer code has been lightly modified 
to allow settings to be read from the mix inverters
  * Added a read batter settings function
  * Adjusted the user agent to create a random ID
* In the future, this functionality may be built into the HA Growatt integration. The dev is aware, but it will require some significant work.