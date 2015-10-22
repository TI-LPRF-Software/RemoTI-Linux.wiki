Please go [here](http://www.ti.com/rf4ce-wiki) for detailed wiki!

***

## New! LiveGraph module
LiveGraph module has been added to /application/common/

This module provides convenience functions to configure, start, and write to a LiveGraph session. The data written is stored in a comma separated values file.

Since configuration settings are stored in the folder where you run the program it is recommended to create separate folders if multiple instance will be run.

The LiveGraph module is integrated in the SimpleApp project. It will automatically start LiveGraph when receiving appropriate data. Special firmware on the device driven by the connected NPI Server is required to get appropriate data.

You can lock the channel by providing optional argument -l x, where x is a valid RF4CE channel. Note that this will disable [Frequency Agility](http://processors.wiki.ti.com/index.php/RemoTI-1.4.0-Developer%27s_Guide#Frequency_Agility).