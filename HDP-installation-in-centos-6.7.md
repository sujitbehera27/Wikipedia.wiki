vim /etc/sysconfig/network

NETWORKING=yes
NETWORKING_IPV6=no
#HOSTNAME=localhost.localdomain
HOSTNAME=lab01.research.com

hostname lab01.research.com

/etc/init.d/network restart

ref:
https://support.rackspace.com/how-to/centos-hostname-change/