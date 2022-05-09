The first step in accessing the test bed is connecting to the head node, Veritas. To do this, type: 

`ssh username@veritas.ittc.ku.edu` 

where username is your KU username and your password is your KU password (not ITTC password). On connected, you will have access to a `README.txt` which explains the layout of the testbed. This includes the names and IP addresses of virtual hosts, TPMs, and other devices. 

To access these other testbed machines, you must have already established connection to Veritas. Within the Veritas connection type:

`ssh username@honesty.ittc.ku.edu`

This command will grant you access to the virtual host Honesty. To connect to other devices, simply replace `honesty` with whatever other device name you want. Again, replace username with your username and use your KU password to login.

To terminate the connection, type:

`exit` 
