## 'direct' or 'proxy' connection mode

If your control panel is equipped with a multi-socket IP module, you are free to choose the connection mode that suits you best, but the default 'direct' mode should work perfectly.

But in the event that your control panel is equipped with a mon-socket IP module, you can then either deactivate the Cloud functions of your control panel and use the 'direct' mode, or use the 'proxy' connection mode.

### Direct Mode

In this mode, 'risco-lan-bridge' will establish a connection to your control panel.
'risco-lan-bridge' then acts as a TCP client and your control panel as a server.
The diagrams below will be more explicit:

Direct mode with a Multi-socket IP module (connected or not to RiscoCloud):
```
 .----------.                       .-----------.                        .----------------.
 |RiscoCloud|<--------------------->|Risco Panel|<---------------------->|risco-lan-bridge|
 '----------'    TCP Cloud Data     '-----------'     TCP Direct Data    '----------------'
```

Direct mode with a Mono-socket IP module (not connected to RiscoCloud):
```
 .-----------.                        .----------------.
 |Risco Panel|<---------------------->|risco-lan-bridge|
 '-----------'     TCP Direct Data    '----------------'
```
To choose this operating mode, the 'SocketMode' option must either be omitted or set to 'direct' :
```
SocketMode: 'direct',
```

### Proxy Mode

In this connection mode, 'risco-lan-bridge' will be inserted between the Panel and the RiscoCloud.
'risco-lan-bridge' will then act as a server on the Panel side and as a client on the RiscoCloud side.
'risco-lan-bridge' will then take care of transmitting the data identified as Cloud data to each of the other two parts and can then communicate directly with the Panel via the socket established by the Panel.
At the same time, the remote connections (via the "Configuration Software") will be listened to in order to replace themselves transparently in order to make this operating mode undetectable.
In this specific case, only the connection / disconnection frames of the remote client will be substituted so that the remote connection can be established and that the remote disconnection does not come to close the channel established between 'risco-lan-bridge' and the Panel.

**IMPORTANT:
For this connection mode to work, it is essential to make the control panel believe that it is connecting to RiscoCloud.
This can be done by modifying the control panel's RiscoCloud connection parameters, indicating the IP address and listening port of the device hosting 'risco-lan-bridge', by redirecting the TCP flow from the control panel to the RiscoCloud (advanced configuration at your router for example) or any other means allowing this operation to be carried out.**

The proxy mode connection diagram looks like this:
```
.----------.           .----------.                       .----------------.                       .-----------.
|  Remote  |           |          |                       |                |                       |           |
|  Client  |<--------->|RiscoCloud|<-------------------------------------------------------------->|Risco Panel|
'----------'   Remote  |          |  |   TCP Cloud Data   |                |   TCP Cloud Data   |  |           |
                Data   '----------'  |                    |                |                    |  '-----------'
                                     |                    |                |                    |             
                                     |                    |                |                    |             
                                     |                    |risco-lan-bridge|                    |  
                                     |                    |                |                    |             
                                     |                    |                |                    |             
                                     ---------------------|----------------|---------------------             
                                        Remote Data or    |      Data      |   TCP Direct Data                
                                       Panel Response's   |   Processing   |    + Remote Data                 
                                       to Remote Client   '----------------'   after treatement    
```
To choose this operating mode, the 'SocketMode' option must either be set to 'proxy' :
```
// Defines the operating mode of the TCP Socket ('direct' or 'proxy') (Optional)
SocketMode: 'proxy',
```

By default, 'risco-lan-bridge' will listen for connections from Panel on TCP Port 33000 and connect to RiscoCloud on TCP port 33000 and URL 'www.riscocloud.com'.

This behavior can be changed by changing the values of the following options:
```
// In Proxy Mode, define the listening TCP port for the Panel to connect (Optional)
ListeningPort: 33000,
// In Proxy Mode, define the TCP port to connect to RiscoCloud (Optional)
CloudPort: 33000,
// In Proxy Mode, define the URL to connect to RiscoCloud (Optional)
CloudUrl: 'www.riscocloud.com',
```