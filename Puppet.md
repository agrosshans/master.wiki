
# Puppet

## install Puppet Master

> > 
***

***
from macOS

https://github.com/benpiper/puppet-fundamentals-lab


> $ cd /Users/grosshaa/Puppet/ ; cd puppetmaster

> $ vagrant box add centos65-base centos65; vagrant up; vagrant ssh

> $ sudo yum -y install nano git ntp

> $ sudo service ntpd start

> $ sudo chkconfig ntpd on

> $ sudo yum -y install http://yum.puppetlabs.com/puppetlabs-release-el-6.noarch.rpm

> $ sudo yum -y install puppet-server

> $ puppet master --version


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




    [vagrant@puppetmaster production]$ sudo ls -la /var/lib/puppet/ssl
    total 36
    drwxrwx--x.  8 puppet puppet 4096 Jun 21 04:34 .
    drwxr-x---. 12 puppet puppet 4096 Jun 21 04:34 ..
    drwxr-xr-x.  5 puppet puppet 4096 Jun 21 04:34 ca
    drwxr-xr-x.  2 puppet puppet 4096 Jun 21 04:34 certificate_requests
    drwxr-xr-x.  2 puppet puppet 4096 Jun 21 04:34 certs
    -rw-r--r--.  1 puppet puppet  958 Jun 21 04:34 crl.pem
    drwxr-x---.  2 puppet puppet 4096 Jun 21 04:34 private
    drwxr-x---.  2 puppet puppet 4096 Jun 21 04:34 private_keys
    drwxr-xr-x.  2 puppet puppet 4096 Jun 21 04:34 public_keys



---
Configuring the IPTables Firewall

allow TCP/8140


    $ vi /etc/sysconfig/iptables
    # Firewall configuration written by system-config-firewall
    # Manual customization of this file is not recommended.
    *filter
    :INPUT ACCEPT [0:0]
    :FORWARD ACCEPT [0:0]
    :OUTPUT ACCEPT [0:0]
    -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    -A INPUT -p icmp -j ACCEPT
    -A INPUT -i lo -j ACCEPT
    -A INPUT -m state --state NEW -m tcp -p tcp --dport 22 -j ACCEPT
    **-A INPUT -m state --state NEW -m tcp -p tcp --dport 8140 -j ACCEPT**
    -A INPUT -j REJECT --reject-with icmp-host-prohibited
    -A FORWARD -j REJECT --reject-with icmp-host-prohibited
    COMMIT


    [vagrant@puppetmaster production]$ sudo service iptables restart
    iptables: Setting chains to policy ACCEPT: filter          [  OK  ]
    iptables: Flushing firewall rules:                         [  OK  ]
    iptables: Unloading modules:                               [  OK  ]
    iptables: Applying firewall rules:                         [  OK  ]

---


## install Puppet Agent

from puppet master (in case of re-install)

> sudo puppet cert clean wiki


from the newly installed host

    sudo yum -y install nano git ntp
    sudo service ntpd start
    sudo chkconfig ntpd on
    sudo yum -y install http://yum.puppetlabs.com/puppetlabs-release-el-6.noarch.rpm
    sudo yum -y install puppet
    sudo vi /etc/hosts

    sudo vi /etc/puppet/puppet.conf


> 172.31.0.201    puppetmaster
>
> 172.31.0.202    wiki
>
> 172.31.0.203    wikitest

 
   
    sudo find /var/lib/puppet/ssl -name wiki.pem -delete
    sudo puppet agent -t


from puppet master (in case of re-install)

    sudo puppet cert sign  wiki



## install modules (from forge.puppet


i.e. mysql

https://forge.puppet.com/puppetlabs/mysql


    sudo puppet module install puppetlabs-mysql --version 3.11.0 --modulepath /etc/puppet/environments/production/modules/
    Notice: Preparing to install into /etc/puppet/environments/production/modules ...
    Notice: Downloading from https://forgeapi.puppetlabs.com ...
    Notice: Installing -- do not interrupt ...
    /etc/puppet/environments/production/modules
    └─┬ puppetlabs-mysql (v3.11.0)
      ├── puppet-staging (v2.2.0)
      └── puppetlabs-stdlib (v4.17.1)
