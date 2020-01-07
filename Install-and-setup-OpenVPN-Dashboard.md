How to set up openVPN Dashboard

Tested on Raspbian 9 "Stretch"

`# apt-get update`

`# apt-get install lighttpd`

`# apt-get install php7.0-cgi`

follow any publicly available instructions on how to enable and test fastcgi and php on lighttpd

follow any publicly available instructions on how to set up an openvpn CA with easy-rsa

[https://help.ubuntu.com/lts/serverguide/openvpn](https://help.ubuntu.com/lts/serverguide/openvpn)

`$ ln -s /etc/lighttpd/conf-available/10-fastcgi.conf /etc/lighttpd/conf-enabled/`

`$ ln -s /etc/lighttpd/conf-available/15-fastcgi-php.conf /etc/lighttpd/conf-enabled/`

copy all files of this repository to the corresponding folders on your system

`# service openvpn restart`

`# chown www-data:root /etc/openvpn/openvpn.log`

`# chown www-data:root /etc/openvpn/openvpn-status.log`

`# service lighttpd stop`

`# service lighttpd start`

browse to http://localhost
default user for admin pages is "admin/admin", and "download/download" for download page
