Table of Contents:

1. Remote Access

2. Testbed Machines

3. Network Layout

4. Virtual Environments

5. Software

6. Storage Space

7. User Groups

8. Booting Image Files on red1 and red2

9. Retrieving, Analyzing and Generating TPM certificates and keys for strongSwan

10. Using TPM 2.0 Keys with strongSwan

##################

1. Remote Access
    
    To access the testbed machines, you must first connect to veritas.ittc.ku.edu, either via RDP or SSH using your KU account (not ITTC) username and password. If you are off-campus, you will need to first be connected to the KU Anywhere VPN. Once you are connected to veritas, you can access the other testbed machines via SSH. 

##################

2. Testbed Machines

    The testbed machines consist of two virtual hosts, two TPM 2.0 workstations, two Reference Evaluation Development (RED) boards, one KVM/QEMU virtual machine with software TPM 2.0 and one Xen virtual machine.

    2.1 veritas - Head node and KVM/QEMU Virtual Host running Fedora 35
	Dell Precision T3610
	CPU: Intel Xeon E5-1607 v2 Quad core
	RAM: 32GB DDR3
	Storage: 2TB RAID1

    2.2 xen - Xen Virtual Host running Fedora 35
	Dell Precision T3610
	CPU: Intel Xeon E5-1607 v2 Quad core
	RAM: 32GB DDR3
	Storage: 2TB RAID1

    2.3 validity - TPM 2.0 node running Fedora 35
	Dell Precision Tower 3620
	CPU: Intel Xeon E3-1220 v5 Quad core
	RAM: 16GB DDR4
	Storage: 256GB NVMe

    2.4 honesty - TPM 2.0 node running Fedora 35
	Dell Precision Tower 3620
	CPU: Intel Xeon E3-1220 v5 Quad core
	RAM: 16GB DDR4
	Storage: 256GB NVMe

    2.5 red1 - Octavo OSD3358-SM-RED (BeagleBone compatible) running Debian 9
	CPU: ARM Cortex-A8 up to 1GHz
	RAM: 512MB
	Storage: 16GB SD Card

    2.6 red2 - Octavo OSD3358-SM-RED (BeagleBone compatible) running Debian 9
	CPU: ARM Cortex-A8 up to 1GHz
	RAM: 512MB
	Storage: 16GB SD Card

    2.7 vtpm0 - KVM/QEMU virtual machine with software TPM 2.0 running Fedora 35 
	CPU: 1 vCPU
	RAM: 4GB
	Storage: 20GB virtual disk

    2.8 vtpm1 - KVM/QEMU virtual machine with software TPM 2.0 running Fedora 35 
	CPU: 1 vCPU
	RAM: 4GB
	Storage: 20GB virtual disk

    2.9 ub0 - KVM/QEMU virtual machine running Ubuntu 22.04
	CPU: 1 vCPU
	RAM: 4GB
	Storage: 20GB virtual disk

    2.10 ub1 - KVM/QEMU virtual machine running Ubuntu 22.04
	CPU: 1 vCPU
	RAM: 4GB
	Storage: 20GB virtual disk

    2.11 ub2 - KVM/QEMU virtual machine running Ubuntu 22.04
	CPU: 1 vCPU
	RAM: 4GB
	Storage: 20GB virtual disk

    2.12 xvm0 - Xen virtual machine running Fedora 35
	CPU: 1 vCPU
	RAM: 4GB
	Storage: 20GB virtual disk

    2.13 armoredpdu - Tripp-Lite Power Distribution Unit which can be managed via telnet. (Load = PDU outlet)
	Load 12: red1
	Load 13: red2
	
#################

3. Network Layout

    The network layout consists of trusted (10.237.124.0/24) and untrusted (129.237.124.0/28) subnets.
    
    3.1 veritas - Network gateway with dual-homed NICs for trusted and untrusted networks
	untrusted interface - enp6s4 - 129.237.124.2
	trusted interface - br0 (bridge with enp0s25) - 10.237.124.1

    3.2 xen
	trusted interface - br0 (bridge with enp0s25) - 10.237.124.4
	
    3.3 validity
	trusted interface - enp0s31f6 - 10.237.124.2

    3.4 honesty
	trusted interface - enp0s31f6 - 10.237.124.3

    3.5 red1
	trusted interface - eth0 - 10.237.124.5

    3.6 red2
	trusted interface - eth0 - 10.237.124.6

    3.7 vtpm0
	trusted interface - enp1s0 - 10.237.124.50

    3.8 vtpm1
	trusted interface - enp1s0 - 10.237.124.51

    3.9 ub0
	trusted interface - eth0 - 10.237.124.52

    3.10 ub1
	trusted interface - eth0 - 10.237.124.53

    3.11 ub2
	trusted interface - eth0 - 10.237.124.54

    3.12 xvm0
	trusted interface - eth0 - 10.237.124.100

    3.13 armoredpdu
	trusted interface - eth0 - 10.237.124.7
    
#################

4. Virtual Environments

    KVM/QEMU and Xen are the two available virtual environments. If additional guest VMs are required, please contact help@ittc.ku.edu to submit a request.
   
    4.1 KVM/QEMU
	Host: veritas
	Guests: vtpm0, vtpm1
	
    4.2 Xen
	Host: xen
	Guests: xvm0 

    4.3 Managing virtual machines
	
	4.3.1 KVM/QEMU - To manage KVM/QEMU virtual machines, connect to veritas.ittc.ku.edu via RDP and open "Virtual Machine Manager" (VMM) from the shortcut panel at the top of the screen, or run "virt-manager" from a terminal within the graphical session. When VMM opens, it will display the QEMU/KVM virtual machines. Select the desired virtual machine and click "Open", to display the virtual console. Click the "Show Virtual Hardware Details" button (light bulb icon) to display and configure the virtual machine hardware.

	4.3.2 Xen - To manage Xen virtual machines, connect to veritas.ittc.ku.edu via RDP. If this is the first time you are connecting to the Xen hypervisor, you must first open a terminal and run "ssh xen" to add the xen public key to your known_hosts file. You can then exit the ssh session and close the terminal. Open "Virtual Machine Manager" (VMM) from the shortcut panel at the top of the screen, or run "virt-manager" from a terminal within the graphical session. If this is the first time you are connecting to the Xen hypervisor, click "File" > "Add connection". From the "Hypervisor" drop-down, select "Xen" and check the "Connect to remote host over SSH" checkbox. Enter your KU username into the "Username" field and "xen" into the "Hostname" field. Check the "Autoconnect" checkbox, and click "Connect". Select the desired virtual machine and click "Open" to display the virtual console. Click the "Show Virtual Hardware Details" button (light bulb icon) to display and configure virtual machine hardware.
		
#################

5. Software
	
    5.1 - git
    	Git is software for tracking changes in any set of files.
    5.2 - repo
	Repo is a tool built on top of Git. Repo helps manage many Git repositories, does the uploads to revision control systems, and automates parts of the development workflow. 
	Before using repo, you must run the following initial commands:
		git config --global user.email "you@example.com"
		git config --global user.name "Your Name"
    5.3 - Docker
	Docker is used to isolate the dependencies from your machine for building seL4, Camkes, and L4v.
    5.4 - seL4
	seL4 is a high-assurance, high-performance operating system microkernel. The seL4 microkernel has been installed on the sdcards for red1 and red2. 
    5.5 - tpm2-tools
	tpm2-tools is a batch of tools for tpm2.0. It is based on tpm2-tss, and is installed on honesty, validity, vtpm0, and vtpm1.
    5.6 - strongSwan
	strongSwan is a multiplatform IPsec implementation. The focus of the project is on strong authentication mechanisms using X.509 public key certificates and optional secure storage of private keys and certificates.
    5.7 - Go Ethereum
	Official Golang execution layer implementation of the Ethereum protocol. Go Ethereum (geth and tools) is installed on honesty and validity.
    5.8 - core-geth
	A highly configurable Go implementation of the Ethereum protocol. core-geth supports the Ethereum Classic Network and is installed on ub0, ub1 and ub2.
    5.9 - Ripple
	Decentralized cryptocurrency blockchain daemon implementing the XRP Ledger in C++. The rippled daemon is installed on ub0, ub1 and ub2.

#################

6. Storage Space

    veritas hosts the NFS shares which provide user home directories and shared storage for project data.

    6.1 NFS shares
	6.1.1 /home/ - The /home/ user directories are hosted on veritas and mounted on each testbed machine for user data.
	6.1.2 /projects/ - The /projects/ directory is hosted on veritas and mounted on each testbed machine for shared project data. The /projects/tpm2-tss and /projects/sel4 folders have been created for this project. If additional project folders are needed, please submit a request to help@ittc.ku.edu.

#################

7. User groups

    The following groups have been configured on each testbed machine.
    
    7.1 - tss - Membership allows remote access and grants some file system permissions.

    7.2 - libvirt - Membership allows management of VMs via Virtual Machine Manager (see section 4.3) without root access.

    7.3 - docker - Membership allows docker container management without root access.

    7.4 - dialout - Membership allows read/write access to the /sdcard mount point on the RED boards

#################

8. Booting Image Files on red1 and red2

    Image files stored on the sdcard can be loaded and ran with the following procedure.

    8.1 - Physically connect the USB serial cable to either red1 or red2.

    8.2 - From veritas, connect to the serial port using picocom (at the time of writing, it is connected to red1).
	picocom /dev/ttyUSB0 -b 115200
    
    8.3 - In a separate terminal, connect to the serial connected device via SSH and restart it with "reboot".

    8.4 - Quickly switch back to your "picocom" terminal from step 8.2 and press space when prompted "Press SPACE to abort autoboot in 2 seconds". This will put you at a => U-Boot prompt.

    8.5 - At the => prompt, enter the following commands to boot the specified image file (located on the device in the /sdcard directory). Replace "sel4test-driver-image-arm-am335x" in the command with the name of the image file you wish to boot to. The sel4test-driver-image-arm-am335x file is already cross-compiled and loaded on the sdcards and can be used to test functionality.
	fatload mmc 0 ${loadaddr} sel4test-driver-image-arm-am335x
	bootm ${loadaddr}

    8.6 - Once booted you can exit picocom by pressing CTRL+a (the picocom escape key) followed by CTRL+x.

    8.7 - To cycle power and boot the RED device back into Debian remotely, you will need to connect to the power distribution unit (PDU) via telnet and cycle the appropriate load (outlet) with the following steps. On veritas, connect to the PDU with "telnet armoredpdu". The username and password are both "localmanager". You will be presented with the Tripp Lite PowerAlert Main Menu. Select 1- Devices -> 5- Loads -> 1- Configuration. Enter the Load number from the first column that you want to manage (red1 is on Load #12, red2 is on Load #13). Select 4- Cycle Load. The device will then boot into Debian from the onboard flash storage. To exit the PDU interface, enter "m" to return to the main menu, then "q" to logout of the device.

#################

9. Retrieving, Analyzing and Generating TPM certificates and keys for strongSwan

    9.1 Deriving and Analyzing Endorsement Keys.
	
	9.1.1 - Verify that you are able to connect to the TPM 2.0 device with the tpm2_getcap command. You'll want to ssh to a workstation with a TPM 2.0 module (validity, honesty, vtpm0, vtpm1, etc).
	   tpm2_getcap handles-persistent

	9.1.2 - Use the strongSwan pki tool to list the persistent key stored under the handle 0x81010001. Note that no signature algorithm is defined, so this persistent key can only be used for encryption.
	   pki --print --type priv --keyid 0x81010001 --debug 2

	9.1.3 - Use the tpm2_createek command to derive a 2048 bit RSA Endorsement Key (EK) in a deterministic way from the secret "Endorsement Primary Seed" unique to each TPM device, and makes the key persistent in the non-volitile memory of the TPM under the object handle 0x81010002.
	   tpm2_createek -G rsa -c 0x81010002

	9.1.4 - Using the tpm2_getcap command again, we can check that the newley derived Endorsement Key has been persisted in the NV RAM.
	   tpm2_getcap handles-persistent

	9.1.5 - Listing the properties for the persisted key ("pki --print --type priv --keyid 0x81010002 --debug 2") shows that the 2048 bit Endorsement Key already exists under the handle 0x81010001 analyzed in 9.1.2 (evident in the matching key fingerprint). We can therefore delete the duplicate key with the following tpm2_evictcontrol command. (Key removal can be verified by running the "tpm2_getcap handles-persistent" command.)
	   tpm2_evictcontrol -c 0x81010002

    9.2 Retrieve and Analyze Endorsement Key Certificates from NV RAM.

	9.2.1 - Most hardware TPMs are shipped with their Endorsement Key Certificates stored in NV RAM. You can list the data objects stored in an NV index with "tpm2_getcap handles-nv-index". Using the command "tpm2_nvreadpublic" you can look for large data objects (check the "size" field) which likely store the X.509 cert.
	   tpm2_nvreadpublic
	   ...
	   0x1c00002:
  	   name: 000b9078b8e02964b79af9f1091ebbb86f19738deb086fb51575adcb47ca8ac2aee6
	   hash algorithm:
	       friendly: sha256
	       value: 0xB
	   attributes:
	       friendly: ppwrite|writeall|ppread|ownerread|authread|policyread|no_da|written|platformcreate
	       value: 0x1100F62
	   size: 908

	9.2.2 - pki can be used to directly list the properties of the EK certificates,
	   pki --print --type x509 --keyid 0x1c00002
	or you can retreive the binary certificate blob from the NV RAM using the tpm2_nvread command,
	   tpm2_nvread 0x01c00002 -C o -o ek_rsa2048.crt
	then list the properties of the EK certificate file.
	   pki --print --type x509 --in ek_rsa2048.crt

    9.3 Generate Persistent Attestation Keys
	
	9.3.1 - A 2048 bit RSA Attestation Key (AK) bound to the RSA EK with handle 0x81010001 can be created with the tpm2_createak command.
	   tpm2_createak -C 0x81010001 -G rsa -g sha256 -s rsassa -c ak_rsa.ctx -u ak_rsa.pub -n ak_rsa.name

	9.3.2 - This key can be made persistent under the handle 0x81010002 with the tpm2_evictcontrol command.
	   tpm2_evictcontrol -C o -c ak_rsa.ctx 0x81010002

	9.3.3 - The properties of the RSA AK (which is a signing key), can be displayed with the pki command.
	   pki --print --type priv --keyid 0x81010002

    9.4 Generate PKCS#10 Certificate Requests
	
	9.4.1 - The pki tool can directly generate PKCS#10 certificate requests self-signed by the TPM 2.0 private key (which exists at handle 0x81010003 in this example) and containing the corresponding public key, as well as the desired end entity identity. The AK at this handle has no password, so press <return> when prompted for the PIN. Replace "hostname" in the command below with the appropriate client hostname.
	   pki --req --type priv --keyid 0x81010003 --dn "O=Trusted Computing, OU=AK RSA, CN=hostname.home.ku.edu" --san hostname.home.ku.edu --outform pem > ak_rsa_req.pem 

	9.4.2 - With openssl we can verify the contents of the generated certificate request.
	   openssl req -in ak_rsa_req.pem -noout -text

    9.5 Issuing Attestation Key Certificates

	9.5.1 - Certification Authority - X.509 end entity certificates have to be signed by an in-house or official external Certification Authority (CA). In our example we are using the strongSec 2016 Root CA which was generated in 2016 with the pki command, creating a 4096 bit RSA key pair.	   
	   pki --gen --type rsa --size 4096 --outform pem > cakey.pem

	9.5.2 - We then create a self-signed CA certificate with a lifetime of 10 years.
	   pki --self --ca --type rsa --in cakey.pem --dn="O=Trusted Computing, CN=Root CA" --lifetime 3652 --outform pem > cacert.pem

	9.5.3 - We can see this by listing the properties with pki.
	   pki --print --type x509 --in cacert.pem
		subject:  "O=Trusted Computing, CN=Root CA"
		issuer:   "O=Trusted Computing, CN=Root CA"
		validity:  not before Jan 11 09:16:44 2022, ok
			  not after  Jan 11 09:16:44 2032, ok (expires in 3651 days)
		serial:    5b:aa:7f:45:d5:05:b1:a4
		flags:     CA CRLSign self-signed
		subjkeyId: c7:79:83:cc:81:4b:e8:8c:f1:bb:0a:cf:30:fe:44:c2:36:4b:03:94
		pubkey:    RSA 4096 bits
		keyid:     3d:a9:d8:13:b2:4c:0c:d5:c0:51:bb:b6:76:24:7e:ed:57:0b:2e:84
		subjkey:   c7:79:83:cc:81:4b:e8:8c:f1:bb:0a:cf:30:fe:44:c2:36:4b:03:94

	9.5.4 - RSA AK Certificate - The PKCS#10 certificate request exported from the TPM is used to generate an RSA Attestation Key certificate signed by the Root CA. NOTE: On the testbed, the same CA key and CA cert are used for both hosts in the existing configurations. These files can be found at /etc/strongswan/swanctl/x509ca/cacert.pem and /etc/strongswan/swanctl/private/cakey.pem on honesty. Use the full path for each when generating the AK cert below. This self-signed cert was generated on honesty using the commands in 9.5.2 and 9.5.3, above. Replace "hostname" in the command below with the appropriate client hostname.
	   pki --issue --cacert cacert.pem --cakey cakey.pem --type pkcs10 --in ak_rsa_req.pem --dn "O=Trusted Computing, OU=AK RSA, CN=hostname.home.ku.edu" --san "hostname.home.ku.edu" --flag serverAuth --lifetime 1827 > ak_rsa_cert.der

	9.5.5 - Display the contents of the generated AK.
	   pki --print --type x509 --in ak_rsa_cert.der

    9.6 Storing Certificates in the NV RAM 

	9.6.1 - A TPM 2.0 has a certain amount of Non Volatile Random Access Memory (NV RAM) that can be used to store arbitrary data, e.g. the X.509 certificates matching the persistent keys. If both the certificates and keys are persisted in the TPM then the system disk of the host can be reformatted at any time without loosing the machine or user credentials. As with smartcards, the needed amount of memory must be reserved first so we check the size of the X.509 ECC certificate.
	   ls -l ak_rsa_cert.der
		-rw-r--r--. 1 r711l999 r711l999 1164 Jan 11 09:25 ak_rsa_cert.der

	9.6.2 - The tpm2_nvdefine command allocates a memory location with a size of 1164 bytes that can be accessed via the handle 0x01800005, which is also referred to as the NV index. (Identify unused handles with "tpm2_getcap handles-nv-index")
	   tpm2_nvdefine 0x01800005 -C o -s 1164 -a 0x2000A
		nv-index: 0x1800005

	9.6.3 - Then we write the certificate file to the NV RAM destination using the tpm2_nvwrite command.
	   tpm2_nvwrite 0x01800005 -C o -i ak_rsa_cert.der

	9.6.4 - If we decide to use the RSA AK certificate externally, we can release the memory assigned to NV index 0x01800005 via the tpm2_nvundefine command.
	   tpm2_nvundefine 0x01800005 -C o

#################

10. Using TPM 2.0 Keys with strongSwan

     10.1 - Configure Private Key Access - Configuration of TPM 2.0 private key access as tokens in the secrets section of swanctl.conf

	secrets {
	   token_ak_rsa {
	      handle = 0x81010003
	   }
	}

     10.2 - Define IPsec Connection - This connection configuration in swanctl.conf references the RSA AK certificate used for client authentication via its handle, i.e. the NV index

	connections {
	 host-host {
	   remote_addrs = 10.237.124.3
	   local {
	     auth = pubkey
	     certs-tpm {
	        handle = 0x01800005
	     }
	   }
	   remote {
	     auth = pubkey
	     id = "O=Trusted Computing, OU=AK RSA, CN=honesty.home.ku.edu"
	   }
	   children {
	     host-host {
	       start_action = trap
	     }
	   }
	 }
	}

     10.3 - Using the swanctl command line tool to interact with the strongSwan daemon
	
	"swanctl --list-conns" lists the loaded connection definitions
	"swanctl --list-certs" lists the loaded certificates
	"swanctl --initiate --child host" initiates a connection named "host" and displays initialization output. Note that on the testbed, connections have been named "host-host", as seen in 10.2
	"swanctl --list-sas" lists established IKE and CHILD security associations along with some statistics