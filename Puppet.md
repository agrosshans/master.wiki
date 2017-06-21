from macOS

https://github.com/benpiper/puppet-fundamentals-lab


$ cd /Users/grosshaa/Puppet/

$ cd puppetmaster
$ vagrant box add centos65-base centos65
$ vagrant up
$ vagrant ssh

$ sudo yum -y install nano git ntp
$ sudo service ntpd start
$ sudo chkconfig ntpd on
$ sudo yum -y install http://yum.puppetlabs.com/puppetlabs-release-el-6.noarch.rpm
$ sudo yum -y install puppet-server
$ puppet master --version