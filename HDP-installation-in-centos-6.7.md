vim /etc/sysconfig/network

NETWORKING=yes
NETWORKING_IPV6=no
#HOSTNAME=localhost.localdomain
HOSTNAME=lab01.research.com

hostname lab01.research.com

/etc/init.d/network restart

Step 1 – Install/Update OpenSSH Server

OpenSSH Server is available under default yum repositories. We can install or update latest OpenSSH server using following command available under yum repositories.

# yum install openssh-server

Step 2: Start OpenSSH Service

After installing openssh latest rpm packages, start the service using following command and make it to auto start on system boot.

# service sshd start
# chkconfig sshd on

Step 3: Open Port in Iptable

If you are using iptables to secure your server, use following command to open port for SSH access.

# iptables -A INPUT -s 192.168.1.0/24 -p tcp --dport 22 -j ACCEPT

ref:
https://support.rackspace.com/how-to/centos-hostname-change/

