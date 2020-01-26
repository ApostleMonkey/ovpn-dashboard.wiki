You OpenVPN server is ready to use. Now generate the client configuration files including the private key, certificates. I have made this process easier for you to generate any number of configurations files using a simple script. Follow the below steps to generate configuration files. Make sure to use correct directory structure.

`mkdir /etc/openvpn/ccd`

`cd /etc/openvpn/ccd`

copy the config creation script from <repo>/ccd to /etc/openvpn/ccd

or

Create a shell script file as below.

`nano make-vpn-client.sh`

copy the content from [make-ovpn-client.sh](https://github.com/ApostleMonkey/ovpn-dashboard/blob/master/etc/openvpn/ccd/make-ovpn-client.sh). Update the OPENVPN_SERVER variable with the correct OpenVPN server ip address and save it.

`chmod +x make-ovpn-client.sh`

`./make-vpn-client.sh vpnclient1`
