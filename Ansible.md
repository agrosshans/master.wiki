# Ansible
---
client hosts:
- node1 192.168.1.38
- node2 192.168.1.39

## How to Install and Configure Ansible on CentOS 7

You can install EPEL by running:

    # yum install epel-release


then install Ansible by running:

    # yum install ansible

more info:
[https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-centos-7](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-centos-7)




How to Install and Configure Ansible on Mac OS X 




Ansible connectivity testing

    $ cat /etc/ansible/hosts
node1  
node2  

    $ ansible all -m ping -i /etc/ansible/hosts -u root
node1 | success >> {
    "changed": false,
    "ping": "pong"
}

node2 | success >> {
    "changed": false,
    "ping": "pong"
}