
# Puppet

## install Puppet Master

> > 
***

***
from macOS

https://github.com/benpiper/puppet-fundamentals-lab

```bash
$ cd /Users/grosshaa/Puppet/ ; cd puppetmaster
```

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

## Custom facts walkthrough

https://docs.puppet.com/facter/3.6/custom_facts.html#structured-facts

Adding custom facts to Facter

Sometimes you need to be able to write conditional expressions based on site-specific data that just isn’t available via Facter, or perhaps you’d like to include it in a template.

Because you can’t include arbitrary Ruby code in your manifests, the best solution is to add a new fact to Facter. These additional facts can then be distributed to Puppet clients and are available for use in manifests and templates, just like any other fact is.


Loading custom facts

Facter offers multiple methods of loading facts:
•$LOAD\_PATH, or the Ruby library load path
•The --custom-dir command line option
•The environment variable ‘FACTERLIB’

You can use these methods to do things like test files locally before distributing them, or you can arrange to have a specific set of facts available on certain machines.


### Two parts of every fact

Most facts have at least two elements:
1.A call to Facter.add('fact_name'), which determines the name of the fact.
2.A setcode statement for simple resolutions, which is evaluated to determine the fact’s value.

Facts can get a lot more complicated than that, but those two together are the most common implementation of a custom fact.


Executing shell commands in facts

Puppet gets information about a system from Facter, and the most common way for Facter to get that information is by executing shell commands. You can then parse and manipulate the output from those commands using standard Ruby code. The Facter API gives you a few ways to execute shell commands:
•To run a command and use the output verbatim, as your fact’s value, you can pass the command into setcode directly. For example: setcode 'uname --hardware-platform'
•If your fact is more complicated than that, you can call Facter::Core::Execution.exec('uname --hardware-platform') from within the setcode do…end block. Whatever the setcode statement returns is used as the fact’s value.
•Your shell command is also a Ruby string, so you need to escape special characters if you want to pass them through.


Note: Not everything that works in the terminal works in a fact. You can use the pipe (|) and similar operators as you normally would, but Bash-specific syntax like if statements do not work. The best way to handle this limitation is to write your conditional logic in Ruby.

Example

To get the output of uname --hardware-platform to single out a specific type of workstation, you create a new custom fact.

1.Start by giving the fact a name, in this case, hardware_platform.

2.Create your new fact in a file, hardware_platform.rb on the Puppet master server:

``` ruby # hardware_platform.rb

Facter.add(‘hardware_platform’) do setcode do Facter::Core::Execution.exec(‘/bin/uname –hardware-platform’) end end ```


3.Use the instructions in the Plugins in Modules page to copy the new fact to a module and distribute it. During your next Puppet run, the value of the new fact is available to use in your manifests and templates.



## hiera

Hiera Config File Format

* Must be valid yaml
* Empty file acceptable
* Empty file uses system defaults


What is Hiera?

Hiera is Puppet’s built-in key/value data lookup system. By default, it uses simple YAML or JSON files, although you can extend it to work with almost any data source. Almost every successful Puppet user relies on it heavily, and you should too.


