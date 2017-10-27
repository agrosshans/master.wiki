# Ansible

Material:

http://docs.ansible.com

https://galaxy.ansible.com/explore#/

Ansible Facts:
https://github.com/lorin/ansible-quickref/blob/master/facts.rst

_ie. to return ansible_os_family

    $ ansible web -m setup -a 'filter=ansible_os_family'

---
client hosts:
- node1 192.168.1.38
- node2 192.168.1.39
- node3 192.168.1.101
- node4 192.168.1.102


## How to Use Git or checkout with SVN using the web URL.

    $ cd /Users/grosshaa/Ansible/ansible-httpd
    $ git clone https://github.com/xcezx/ansible-httpd.git


## How to Install and Configure Ansible on CentOS 7

You can install EPEL by running:

    # yum install epel-release


then install Ansible by running:

    # yum install ansible

more info:
[https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-centos-7](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-centos-7)




### How to Install and Configure Ansible on Mac OS X 

**Brew Install**
If you already have Homebrew installed, then it is as simple as:

    $ brew install ansible


### Ansible connectivity testing

    cat /etc/ansible/hosts
    [servers]
    node1 ansible_ssh_host=192.168.1.38
    node2 ansible_ssh_host=192.168.1.39


    $ ansible all -m ping -i /etc/ansible/hosts -u ansuser
    node1 | success >> {
        "changed": false,
        "ping": "pong"
    }

    node2 | success >> {
        "changed": false,
        "ping": "pong"
    }

Now run a live command on all of your nodes:

    $ ansible all -i /etc/ansible/hosts -a "/bin/echo hello" -u ansuser
    node1 | success | rc=0 >>
    hello

    node2 | success | rc=0 >>
    hello


### Introduction To Ad-Hoc Commands

[http://docs.ansible.com/ansible/intro_adhoc.html](http://docs.ansible.com/ansible/intro_adhoc.html)

Now run a yum update on all of your nodes:

    $ ansible all -i /etc/ansible/hosts -m yum -a "name=* state=latest" -u root
or
    $ ansible all -i /etc/ansible/hosts -m yum -a "name=* state=latest" -u ansuser -b --become-method=sudo --become-user=root


### Executing A Playbook

    $ ansible-playbook --syntax-check playbook.yml (check the syntax)
    $ ansible-playbook -C playbook.yml (dry-run)
    $ ansible-playbook --step playbook.yml (step by step run of a playbook)
    $ ansible-playbook playbook.yml -f 10


### Display facts

    $ ansible -i inventory web1 -m setup -a "filter=ansible_distribution_major_version"       


### post-install of CentOS systems

    $ cd /usr/local/etc/ansible ; ansible-playbook configure_sudoers.yml -u root
    $ cd /usr/local/etc/ansible ; ansible-playbook install_epel.yml -u ansuser
    $ cd /usr/local/etc/ansible ; ansible-playbook install_git.yml -u ansuser
    $ cd /usr/local/etc/ansible ; ansible-playbook install_latest_updates.yml -u ansuser

### Install roles from ansible galaxy

    $ ansible-galaxy install jgeusebroek.epel       

it goes under /Users/grosshaa/.ansible/roles/

### Use MacVim editor for ansible

[http://onebigfunction.com/vim/2015/01/15/fresh-start-with-macvim/](http://onebigfunction.com/vim/2015/01/15/fresh-start-with-macvim/)