sudo passwd
su
sudo apt-get install vim
vim /etc/hostname
root@lab02:~# cat /etc/hostname
lab02

vim /etc/hosts
root@lab02:~# cat /etc/hosts
127.0.0.1	localhost
127.0.1.1	lab02.research.com lab02
192.168.0.19      lab02.research.com lab02
192.168.0.20      lab01.research.com   
# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

service hostname restart
sudo /etc/init.d/networking restart

Test if it has been set properly or not

root@lab01:~# hostname -f
lab01.research.com
root@lab01:~# hostname -s
lab01
root@lab01:~# hostname -d
research.com
root@lab01:~# hostname
lab01

Install ssh server on ubuntu
apt-get install openssh-server

sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.factory-defaults
sudo chmod a-w /etc/ssh/sshd_config.factory-defaults
SET DHCP
https://help.ubuntu.com/community/NetworkConfigurationCommandLine/Automatic

sudo /etc/init.d/networking restart
sudo restart ssh
SET 
SET UP
ssh-keygen
cat id_rsa.pub >> authorized_keys
chmod 700 ~/.ssh

chmod 600 ~/.ssh/authorized_keys

cd /etc/apt/sources.list.d/
sudo wget --output-document=/etc/apt/sources.list.d/ambari.list http://public-repo-1.hortonworks.com/ambari/ubuntu12/2.x/updates/2.0.1/ambari.list
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com B9733A7A07513CAD
sudo apt-get update
sudo apt-get install ambari-server
apt-get install ntp
service ntp restart
REF:
http://www.lowlevelmanager.com/2011/09/fix-linux-dns-issues-with-local.html
http://superuser.com/questions/704785/ping-cant-resolve-hostname-but-nslookup-can
http://dataminded.be/blog/how-install-hortonworks-hdp-22-ubuntu-1204
