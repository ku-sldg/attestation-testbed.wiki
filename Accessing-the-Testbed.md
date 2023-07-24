The first step in accessing the test bed is connecting to the head node, Veritas. To do this, type: 

`ssh username@veritas.ittc.ku.edu` 

where username is your KU username and your password is your KU password (not ITTC password).

Things to NOTE:  
1. You must be on a KU network or VPN in order to connect.
1. Use your alpha-numeric ku-id as username.

Once connected, you will have access to a `README.txt` which explains the layout of the testbed. This includes the names and IP addresses of virtual hosts, TPMs, and other devices. 

To access these other testbed machines, you must have already established connection to Veritas. Within the Veritas connection type:

`ssh username@IPaddress`

This command will grant you access to the virtual host with the specified `IPaddress`. The IP addresses are found in the `Network Layout` section of the README.txt within Veritas. Again, replace username with your username and use your KU password to login.

To terminate the connection, type:

`exit` 
