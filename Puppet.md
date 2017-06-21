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


[vagrant@puppetmaster environments]$ cat /etc/puppet/puppet.conf 
[main]
    # The Puppet log directory.
    # The default value is '$vardir/log'.
    logdir = /var/log/puppet

    # Where Puppet PID files are kept.
    # The default value is '$vardir/run'.
    rundir = /var/run/puppet

    # Where SSL certificates are kept.
    # The default value is '$confdir/ssl'.
    ssldir = $vardir/ssl

[agent]
    # The file in which puppetd stores a list of the classes
    # associated with the retrieved configuratiion.  Can be loaded in
    # the separate ``puppet`` executable using the ``--loadclasses``
    # option.
    # The default value is '$confdir/classes.txt'.
    classfile = $vardir/classes.txt

    # Where puppetd caches the local configuration.  An
    # extension indicating the cache format is added automatically.
    # The default value is '$confdir/localconfig'.
    localconfig = $vardir/localconfig

[vagrant@puppetmaster environments]$ sudo mkdir -p /etc/puppet/environments/production/{modules,manifests}
[vagrant@puppetmaster environments]$ cd /etc/puppet/environments/production/
[vagrant@puppetmaster production]$ ls
manifests  modules

$ sudo vi environment.conf
    modulepath = /etc/puppet/environments/production/modules
    environment_timeout = 5s

$ cd /etc/puppet/ 
$ sudo vi puppet.conf

[main]
    # The Puppet log directory.
    # The default value is '$vardir/log'.
    logdir = /var/log/puppet

    # Where Puppet PID files are kept.
    # The default value is '$vardir/run'.
    rundir = /var/run/puppet

    # Where SSL certificates are kept.
    # The default value is '$confdir/ssl'.
    ssldir = $vardir/ssl

    dns_alt_names = puppet,puppetmaster

[agent]
    # The file in which puppetd stores a list of the classes
    # associated with the retrieved configuratiion.  Can be loaded in
    # the separate ``puppet`` executable using the ``--loadclasses``
    # option.
    # The default value is '$confdir/classes.txt'.
    classfile = $vardir/classes.txt

    # Where puppetd caches the local configuration.  An
    # extension indicating the cache format is added automatically.
    # The default value is '$confdir/localconfig'.
    localconfig = $vardir/localconfig

[master]
    environmentpath = $confdir/environments
    basemodulepath = $confdir/modules:/opt/puppet/share/modules


$ sudo setenforce permissive
$ sudo sed -i 's/=enforcing/=permissive/g' /etc/sysconfig/selinux 



