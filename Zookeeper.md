# Zookeeper



## ZooKeeper Getting Started Guide
[https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html#ch_GettingStarted](https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html#ch_GettingStarted)

## Install with Ansible

    $ cd /usr/local/etc/ansible
    $ cat hosts
    [servers]
    zoo1 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2222 ansible_ssh_user=vagrant ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key
    zoo2 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2200 ansible_ssh_user=vagrant ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key
    zoo3 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2201 ansible_ssh_user=vagrant  ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key


## from macbook
    $ ansible-playbook install_zookeeper.yml


## zookeeper base install

> /usr/share/zookeeper/

## zookeeper config

> /etc/zookeeper/conf_example/zoo.cfg

## start ZooKeeper:

    $ cd /usr/share/zookeeper/ ; bin/zkServer.sh start

## Connecting to ZooKeeper

    $ cd /usr/share/zookeeper/ ; bin/zkCli.sh -server 127.0.0.1:2181