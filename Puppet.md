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



Generating Certificates (only on the purpose master)

[vagrant@puppetmaster production]$ sudo puppet master --verbose --no-daemonize
Notice: /File[/etc/puppet/environments/production]/seluser: seluser changed 'unconfined_u' to 'system_u'
Info: Creating a new SSL key for ca
Info: Creating a new SSL certificate request for ca
Info: Certificate Request fingerprint (SHA256): 40:9D:34:D2:53:77:7C:5B:DC:9F:14:9C:45:E3:7A:C5:5C:3E:2B:DA:FF:D8:31:1A:AF:3B:04:99:82:DB:8E:63
Notice: Signed certificate request for ca
Info: Creating a new certificate revocation list
Info: Creating a new SSL key for puppetmaster
Info: csr_attributes file loading from /etc/puppet/csr_attributes.yaml
Info: Creating a new SSL certificate request for puppetmaster
Info: Certificate Request fingerprint (SHA256): B6:14:A4:37:FF:AC:D6:B1:03:9C:FB:2F:00:42:5D:0E:FA:11:5C:2A:92:ED:59:74:C5:6B:78:24:32:26:77:DF
Notice: puppetmaster has a waiting certificate request
Notice: Signed certificate request for puppetmaster
Notice: Removing file Puppet::SSL::CertificateRequest puppetmaster at '/var/lib/puppet/ssl/ca/requests/puppetmaster.pem'
Notice: Removing file Puppet::SSL::CertificateRequest puppetmaster at '/var/lib/puppet/ssl/certificate_requests/puppetmaster.pem'
Notice: Starting Puppet master version 3.8.7

**CTRL+C**
^CNotice: Caught INT; exiting
