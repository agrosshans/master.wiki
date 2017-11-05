

https://www.vagrantup.com

full example available at: https://github.com/rekibnikufesin/puppet-developer/blob/module03-vagrant/vagrant/Vagrantfile

Discover Vagrant Boxes at https://app.vagrantup.com/boxes/search



## install vagrant-hostmanager

> $ vagrant plugin install vagrant-hostmanager       

## install vagrant plugins for virtualbox

> $ vagrant plugin install vagrant-vbguest              



## create Vagrantfile
> $ vi Vagrantfile        

    # -*- mode: ruby -*-
    # vi: set ft=ruby :
    
    Vagrant.configure(2) do |config|
    
      config.hostmanager.enabled = true
      config.hostmanager.ignore_private_ip = false
      config.hostmanager.include_offline = true
    
      config.vm.define "puppet" do |puppet|
        # Puppetmaster on CentOS 7
        puppet.vm.box = "centos/7"
        puppet.vm.hostname = "puppet.example.com"
        puppet.vm.network :private_network, ip: "10.0.0.10"
        puppet.hostmanager.aliases = %w(puppet)
      end
    
      config.vm.define "agent1" do |agent1|
        # Puppet agent on CentOS 7
        agent1.vm.box = "centos/7"
        agent1.vm.hostname = "agent1.example.com"
        agent1.vm.network :private_network, ip: "10.0.0.11"
        agent1.hostmanager.aliases = %w(agent1)
      end
    
      config.vm.define "agent2" do |agent2|
        # Puppet agent on CentOS 7
        agent2.vm.box = "centos/7"
        agent2.vm.hostname = "agent2.example.com"
        agent2.vm.network :private_network, ip: "10.0.0.12"
        agent2.hostmanager.aliases = %w(agent2)
      end
    
    end



## shows information about all known Vagrant environments

    $ vagrant global-status        
> 53c32a3  ha-web-mgmt  virtualbox running  /Users/grosshaa                                                                   
> 5f3274a  ha-web1      virtualbox running  /Users/grosshaa                                                                    
> f39a585  ha-web2      virtualbox running  /Users/grosshaa                                                                     
> 82fc7a2  ha-web3      virtualbox running  /Users/grosshaa               


    $ vagrant up 82fc7a2         



## vagrant global-status        

This command will tell you the state of all active Vagrant environments on the system for the currently logged in user.      


This command does not actively verify the state of machines, and is instead based on a cache. Because of this, it is possible to see stale results (machines say they're running but they're not). For example, if you restart your computer, Vagrant would not know. To prune the invalid entries, run global status with the --prune flag.


    $ vagrant global-status --prune       



You can change the starting directory where Vagrant looks for a Vagrantfile by setting the VAGRANT_CWD environmental variable to some other path.


    $ export VAGRANT_CWD=~/.vagrant.d/       
