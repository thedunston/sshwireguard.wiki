**If you already have Wireguard installed** be sure you have the other pre-requisites.

 <pre>apache2 php php-ssh2 php-sqlite3 sqlite3 php-mbstring php-imagick jq bc qrencode</pre>
 
Clone the repo and run the setup script:

<pre>
git clone https://github.com/thedunston/nowire.git
cd nowire/
sudo bash nowire-setup.bash
wg-quick up wg0
sudo systemctl enable wg-quick@wg0
</pre>