Please go [here](http://www.ti.com/rf4ce-wiki) for detailed wiki!

***

## New! LiveGraph module
LiveGraph module has been added to /application/common/

This module provides convenience functions to configure, start, and write to a LiveGraph session. The data written is stored in a comma separated values file.

Since configuration settings are stored in the folder where you run the program it is recommended to create separate folders if multiple instance will be run.

The LiveGraph module is integrated in the SimpleApp project. It will automatically start LiveGraph when receiving appropriate data. Special firmware on the device driven by the connected NPI Server is required to get appropriate data.

You can lock the channel by providing optional argument -l x, where x is a valid RF4CE channel. Note that this will disable [Frequency Agility](http://processors.wiki.ti.com/index.php/RemoTI-1.4.0-Developer%27s_Guide#Frequency_Agility).

### Detailed Guide for RSSI plotting
1. Acquire as many devices as there are channels you want to monitor. Any device that you can drive with NPI Server will suffice.
2. Flash special firmware onto the devices. This firwmare will forward RSSI samples to the host after stack is started with RTI_InitReq().
3. Start an NPI Server for each of the devices. Note that the special firmware for a UART based device sets the baudrate to 230400, not 115200 as it is by default. Modify this on line 153 in the [configuration file](https://github.com/TI-LPRF-Software/RemoTI-Linux/blob/master/Projects/tools/LinuxHost/configuration/x86/RemoTI_RNP_ACM0.cfg). Example:

    `/LinuxHost$ ./out/NPI_lnx_x86_server configuration/x86/RemoTI_RNP_ACM0.cfg`

4. Create a folder for each channel you want to monitor, e.g. /simple/Ch15 as a folder for monitoring Channel 15.
5. Install [LiveGraph](http://www.live-graph.org/download.html) simply by downloading and unzipping.
6. Update the [path](https://github.com/TI-LPRF-Software/RemoTI-Linux/blob/master/Projects/tools/LinuxHost/application/common/liveGraph.c#L84) used in the `startCommand`, which currently is `java -jar $TORB/Downloads/LiveGraph.1.14.Application.bin/LiveGraph.1.14.Application.bin.jar`. This should point to the version of LiveGraph you just installed.
7. Recompile [SimpleApp](https://github.com/TI-LPRF-Software/RemoTI-Linux/tree/master/Projects/tools/LinuxHost/application/simple) now that you have modified the liveGraph module source.

    `/simple$ make`

8. Start SimpleApp from within each of these new folders. Example:

    `/simple/Ch15$ ../out/SIMPLE_lnx_x86_client -D 127.0.0.1:2530 -l 15`

Start as Target, menu option 't'. Then, if the firmware on the device is providing 100 RSSI samples at a time, LiveGraph will open and start plotting your data.