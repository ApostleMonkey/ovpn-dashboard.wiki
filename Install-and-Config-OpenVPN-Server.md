Guide to installing and setting up Open VPN on Raspbian 9 "Stretch". slight update to [https://tecadmin.net/install-openvpn-server-ubuntu/](https://tecadmin.net/install-openvpn-server-ubuntu/)

------- 

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install openvpn easy-rsa`

------- 

Extract the server config from the samples:

`gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz > /etc/openvpn/server.conf`

or, cp the server conf from this repo:

`sudo cp <repo>/etc/openvpn/server.conf /etc/openvpn/server.conf`

------- 

Then allow IP forwarding on the server by executing the below commands:

`echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf`

`sudo sysctl -p`

Masquerade the internet traffic coming from VPN network to systems local network interface.

`sudo modprobe iptable_nat`

`sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o wlan0 -j MASQUERADE`

------- 

create CA

`sudo make-cadir /etc/openvpn/openvpn-ca/`

`cd /etc/openvpn/openvpn-ca/`

Setup CA variables

`sudo nano vars`

Add your own variables and change the following:

`export KEY_CONFIG="$EASY_RSA/whichopensslcnf $EASY_RSA"`

to (your relevant openssl config)

`export KEY_CONFIG="$EASY_RSA/openssl-1.0.0.cnf"`

Load the values in system environment.

`source vars`

`./clean-all`

`./build-ca`

Wait a while follow prompts

`./build-key-server server`

Wait a while follow prompts

------- 

Create Keys

`openssl dhparam -out /etc/openvpn/dh2048.pem 2048`

Wait a long time

`openvpn --genkey --secret /etc/openvpn/openvpn-ca/keys/ta.key`

`cd /etc/openvpn/openvpn-ca/keys`

`sudo cp ca.crt ta.key server.crt server.key /etc/openvpn`

------- 

The server should be ready. Now Start it and check the status

`sudo systemctl start openvpn@server`

`sudo systemctl status openvpn@server`

-------

If you encounter issues the following will be of use:

`less /etc/openvpn/openvpn.log`

`sudo systemctl status openvpn@server`