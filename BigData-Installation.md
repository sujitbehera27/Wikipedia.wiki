vim /etc/hostname
root@lab02:~# cat /etc/hostname
lab02

vim /etc/hosts
root@lab02:~# cat /etc/hosts
127.0.0.1	localhost
127.0.1.1	lab02.research.com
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

Install ssh server on ubuntu
apt-get install openssh-server

sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.factory-defaults
sudo chmod a-w /etc/ssh/sshd_config.factory-defaults

sudo restart ssh