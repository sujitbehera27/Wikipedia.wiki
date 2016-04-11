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

[root@lab01 ~]# vim /etc/selinux/config
setenforce 0
/etc/init.d/iptables stop
[root@lab01 ~]# cat /etc/yum/pluginconf.d/refresh-packagekit.conf
[main]
enabled=0

yum install ntpd
[root@lab02 ~]# chkconfig ntpd on
[root@lab02 ~]# service ntpd restart 


# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#	enforcing - SELinux security policy is enforced.
#	permissive - SELinux prints warnings instead of enforcing.
#	disabled - SELinux is fully disabled.
#SELINUX=enforcing
SELINUX=disabled
# SELINUXTYPE= type of policy in use. Possible values are:
#	targeted - Only targeted network daemons are protected.
#	strict - Full SELinux protection.
SELINUXTYPE=targeted


Step 3: Open Port in Iptable

If you are using iptables to secure your server, use following command to open port for SSH access.

# iptables -A INPUT -s 192.168.0.19/24 -p tcp --dport 22 -j ACCEPT
https://docs.hortonworks.com/HDPDocuments/Ambari-2.2.0.0/bk_Installing_HDP_AMB/content/_set_up_password-less_ssh.html

http://docs.hortonworks.com/HDPDocuments/Ambari-2.1.0.0/bk_Installing_HDP_AMB/content/_download_the_ambari_repo_lnx6.html
ref:
https://support.rackspace.com/how-to/centos-hostname-change/

debug for non connetivity
https://ambari.apache.org/1.2.4/installing-hadoop-using-ambari/content/ambari-chap1-5-7.html

UNINSTALL--

yum erase ambari-server
rm -rf /var/lib/ambari-server
rm -rf /var/run/ambari-server
rm -rf /usr/lib/amrbari-server

yum install ambari-server

https://hadoopjournal.wordpress.com/2015/07/25/hadoop-cluster-setup-ambari-installation-and-configuring-metastore-database/

http://tecadmin.net/install-google-chrome-in-centos-rhel-and-fedora/#


****************************
HUE

/etc/init.d/hue restart
http://gethue.com/hadoop-hue-3-on-hdp-installation-tutorial/