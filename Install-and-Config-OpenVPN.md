Guide to installing and setting up Open VPN on Raspbian 9 "Stretch". slight update to [https://tecadmin.net/install-openvpn-server-ubuntu/](https://tecadmin.net/install-openvpn-server-ubuntu/)

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install openvpn easy-rsa`

`gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz > /etc/openvpn/server.conf`

change config to server.conf

Do some network settings to allow users access the server on the same network of OpenVPN server.First, Allow IP forwarding on the server by executing the below commands to set net.ipv4.ip_forward value to 1 in /etc/sysctl.conf file.

`echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf`

`sudo sysctl -p`

Masquerade the internet traffic coming from VPN network (10.8.0.0/24) to systems local network interface (eth0). Where 10.8.0.0 is my VPN network and eth0 is network interface of my system.

`sudo modprobe iptable_nat`

`sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE`

create CA

`sudo make-cadir /etc/openvpn/openvpn-ca/`

`cd /etc/openvpn/openvpn-ca/`

Setup CA variables

`sudo nano vars`

add your own variables and change the following:

`export KEY_CONFIG="$EASY_RSA/whichopensslcnf $EASY_RSA"`

to

`export KEY_CONFIG="$EASY_RSA/openssl-1.0.0.cnf"`

Load the values in system environment.

`source vars`

`./clean-all`

`./build-ca`

Wait a while follow prompts

`./build-key-server server`

Wait a while follow prompts

`openssl dhparam -out /etc/openvpn/dh2048.pem 2048`

Wait a long time