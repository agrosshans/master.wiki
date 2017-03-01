# Zookeeper



## ZooKeeper Getting Started Guide
[https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html#ch_GettingStarted](https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html#ch_GettingStarted)

## Install with Ansible

    $ cd /usr/local/etc/ansible
    $ ansible-playbook install_zookeeper.yml
    $ cat hosts
    [servers]
    zoo1 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2222 ansible_ssh_user=vagrant ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key
    zoo2 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2200 ansible_ssh_user=vagrant ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key
    zoo3 ansible_ssh_host=127.0.0.1 ansible_ssh_port=2201 ansible_ssh_user=vagrant  ansible_ssh_private_key_file=/Users/grosshaa/.vagrant.d/insecure_private_key




    # /usr/share/zookeeper/bin/zkCli.sh 