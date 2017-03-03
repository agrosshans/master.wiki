# Zookeeper



## ZooKeeper Getting Started Guide
[https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html#ch_GettingStarted](https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html#ch_GettingStarted)

## Install with Ansible

from Aureliens-MacBook-Pro::

    $ cd /usr/local/etc/ansible
    $ ansible-galaxy install tkuhlman.zookeeper

    $ cat Vagrantfile
    VAGRANTFILE_API_VERSION = "2"
    
    Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
      # Use the same key for each machine
       config.ssh.insert_key = false
    
      config.vm.define "zoo1" do |zoo1|
        zoo1.vm.box = "ubuntu/trusty64"
        config.vm.network "private_network", ip: "192.168.56.31"
      end
      config.vm.define "zoo2" do |zoo2|
         zoo2.vm.box = "ubuntu/trusty64"
        config.vm.network "private_network", ip: "192.168.56.32"
      end
      config.vm.define "zoo3" do |zoo3|
        zoo3.vm.box = "ubuntu/trusty64"
        config.vm.network "private_network", ip: "192.168.56.33"
      end
    end

from Aureliens-MacBook-Pro::

    $ cat hosts
    [servers]
    zoo1 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2222 ansible_ssh_user=vagrant ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key
    zoo2 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2200 ansible_ssh_user=vagrant ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key
    zoo3 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2201 ansible_ssh_user=vagrant  ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key


## run Ansible playbook to install zookeeper

from Aureliens-MacBook-Pro::

    $ ansible-playbook install_zookeeper.yml


## zookeeper base install

> /usr/share/zookeeper/


## copy it for multiple instances

> cd /usr/share/zookeeper/ ; cp -r zookeeper/ zookeeper-1/

## Create a configuration file. This file can be called anything. Use the following settings as a starting point:

> tickTime=2000
> dataDir=/var/lib/zookeeper/
> clientPort=2181
> initLimit=5
> syncLimit=2
> server.1=zoo1:2888:3888
> server.2=zoo2:2888:3888
> server.3=zoo3:2888:3888

## start ZooKeeper:

    $ cd /usr/share/zookeeper-*/ ; bin/zkServer.sh start

## Connecting to ZooKeeper

    $ cd /usr/share/zookeeper-*/ ; bin/zkCli.sh -server 127.0.0.1:2181


## Practice 

[http://blog.d2-si.fr/2015/11/05/apache-kafka-3/](http://blog.d2-si.fr/2015/11/05/apache-kafka-3/)