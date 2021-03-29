Since the VPN IP may be behind NAT, the client scripts will need to be edited manually before distributing to users to setup their VPN peer.

Edit the client script client-nowire.sh and add the FQDN of your Public VPN server IP or hostname.

*vpn_server=""*

and

*ping_ip=""*

The ping_ip should be a host that the user can ping when they connect to the VPN to test their connectivity is working.

#### On the VPN peers

Run the script:  

<pre>sudo bash client-nowire.sh -h</pre>

 to see options.  

The command will check to ensure all the appropriate packages are installed, download missing packages (if necessary), and then prompt the user for the SSH username and SSH Password.

<pre>sudo bash client-nowire.sh -i</pre>

The Powershell script will elevate the user if they are not running as an administrator.

