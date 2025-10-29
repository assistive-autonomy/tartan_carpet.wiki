* Make sure the ethernet cable from the modem (router) is connected to the rear of the server
* Check `ifconfig` and see if server got an ip from the router
* If not: `sudo netplan apply`, you'll lose connection, but hopefully it will then recover.

Real issue was NTRIP Edu SmartNet license expired. When renewed, NTRIP client worked as expected.