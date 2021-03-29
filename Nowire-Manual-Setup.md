If you want to edit the scripts manually then add the full path of the wireguard configuration file to the top of get_vpn_info.bash and get_max_ips.bash to the WG_CONFIG line.  Edit the files nowire/config.php and change the settings as needed there, as well.

Copy all files in this directory to the location of $WG_SERVER_SCRIPT_PATH

Change permissions so it is read, write, and execute by the web server user and make the scripts editable by a non-privileged user because a sudo command will be used to execute the scripts as root.

Recommended commands (Tested on Ubuntu 18.04 and 20.04, but the paths are based on your setup):

<pre>
mkdir -p /var/peers/wireguard-nowire/{tmp,clients}
chmod 700 /var/peers/wireguard-nowire/
chown www-data: /var/peers/wireguard-nowire/{tmp,clients}
cp get_vpn_info.bash wireguard-server.sh /var/peers/wireguard-nowire/
chown nobody: /var/peers/wireguard-nowire/{get_vpn_info.bash,wireguard-server.sh}
chown www-data: /var/peers/wireguard-nowire/tmp/
chown www-data: /var/peers/wireguard-nowire/otp
</pre>

Edit your */etc/sudoers* file or use:

<pre>visudo</pre>

and add the line below and change *hostname* to your web server's hostname:

<pre>www-data hostname = NOPASSWD: /bin/bash /var/peers/wireguard-nowire/tmp/wg-add.bash</pre>

Copy the wgcheck.php script to the web root.  Currently, a directory named "nowire" is required in the webroot

<pre>
cp -rp nowire /var/www/html/nowire
chown nobody: /var/www/html/nowire/{config.php,wgcheck.php}
</pre>

Finally, copy the *nowire* directory into your web root.

Clone the repo and run the setup script.  When you run the setup script, be sure it points to the directories you selected if different than the defaults above:

<pre>

git clone https://github.com/thedunston/nowire.git
cd nowire/
HEADLESS_INSTALL=y sudo ./wireguard-server.sh --install
sudo bash nowire-setup.bash
wg-quick up wg0
sudo systemctl enable wg-quick@wg0
</pre>

If you want to manually configure your wireguard settings then run:


<pre>

git clone https://github.com/thedunston/nowire.git
cd nowire/
sudo ./wireguard-server.sh --install
sudo bash nowire-setup.bash
wg-quick up wg0
sudo systemctl enable wg-quick@wg0
</pre>
