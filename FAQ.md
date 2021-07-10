**I do not know the IP address of my control panel?**

**I do not know the TCP port of my control unit?**

**I do not know the access code of my control unit?**
By default this code is 5678 but it may have been changed during installation (rare).
If the 'DiscoverCode' option is set to true, risco-lan-bridge will detect this case and seek to discover the access code.
This procedure is a "bruteforce" attack with nearly 6,000,000 possible code.
This procedure can therefore take a very long time to be successful - at the rate of one attempt per 100ms (Risco units respond slowly) it takes up to 7 days in the worst case.
_When the access code is discovered, it is indicated in the logs which allows you to retrieve it to update the plugin configuration so as not to have to detect it each time risco-lan-bridge is launched._

**I do not know the encryption key of my control unit?**
As with the access code, risco-lan-bridge can find this key.
Unlike the detection of the access code which can be very long, this operation is very fast and should last less than 60 seconds (even less than 10 seconds in my tests) on most systems.
_When the encryption key is discovered, it is indicated in the logs which allows you to retrieve it to update the plugin configuration so as not to have to detect it each time risco-lan-bridge is launched._
