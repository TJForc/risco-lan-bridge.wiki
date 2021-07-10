## Module import
```
const  RiscoTCPPanel = require('risco-lan-bridge');
```
You will thus obtain an object allowing you to instantiate the following sub-objects:
* Agility
* Wicomm
* WicommPro
* LightSYS
* ProSYSPlus
* GTPlus

*Currently, the ProSYSPLus and GTPlus panels are identical, so you can instantiate one or the other if you have one of these two panels BUT, in the case of a different choice of evolution for these two products it is preferable to consider them as two different panel.*
## Options

First, you need to set the options that will be used to instantiate a RiscoPanel object:
```
// All the values shown below are the default values (except for the logger and log options)
let  Options = {
// Define Panel IP Address (Optional)
Panel_IP:  '192.168.0.100',
// Define Panel TCP Port (Optional)
Panel_Port:  1000,
// Define Panel Access Code (Optional)
Panel_Password:  5678,
// Define Panel ID (Optional)
Panel_Id:  '0001',
// Activate autodiscover (Optional)
AutoDiscover:  true,
// Defines the waiting time for a reconnection in ms (Optional)
ReconnectDelay:  10000,
// Defines automatic connection (Optional)
AutoConnect:  true,
// Defines if the plugin should deactivate RiscoCloud on the control panel (Optional)
Disable_RiscoCloud:  true,
// Defines if the plugin should discover the access codes and the Id panel automatically (Optional)
DiscoverCode:  true,
// Defines an overload function for logging (Optional)
logger:  logger_function,
// Defines a specific channel for logs (Optional - default channel is 'console')
log:  log_channel
// Reserved for future use
// Ultimately, the plugin will be able to host an FTP server to record the captures from PirCam
// SupportPirCam: false
};
```
All of the options discussed above are optional and the values shown are the default options.

## Instantiation and Connection

Once the options have been defined, you can invoke an object corresponding to the type of panel installed.

Create Agility Object
```
let  RPanel = new  RiscoTCPPanel.Agility(Options);
```
 Or create WiComm Object
```
let  RPanel = new  RiscoTCPPanel.WiComm(Options);
```
 Or create WiCommPro Object
```
let  RPanel = new  RiscoTCPPanel.WiCommPro(Options);
```
 Or create LightSYS Object
```
let  RPanel = new  RiscoTCPPanel.LightSys(Options);
```
 Or create ProsysPlus Object
```
let  RPanel = new  RiscoTCPPanel.ProsysPlus(Options);
```
 Or create GTPlus Object
```
let  RPanel = new  RiscoTCPPanel.GTPlus(Options);
```
The connection to the control panel will be automatically established.
For a manual connection (Autoconnect options disabled), you will have to initiate it as follows:
```
RPanel.Connect();
```
## Events 
Once the connection is successful and all devices discovered, the Panel Object will be ready to operate and emit an event _'SystemInitComplete'_ to signify that it is operational.

You can then intercept this event and act as you wish:
```
RPanel.on('SystemInitComplete', () => {
    console.log(`Initialisation Complete`)
});
```