# SAMBA


***

    hostname:
    
    * 192.168.124.41 samba-dc1.lanathome.org samba-dc1
    * 192.168.124.42 samba-dc2.lanathome.org samba-dc2
    
***

OS distribution & version:

    root@samba-dc1:~# cat /etc/debian_version
    
    13.1


***
install packages

    # apt-get install -y samba smbclient winbind krb5-user krb5-config

    # cp -p /etc/samba/smb.conf{,.orig}

    # sudo systemctl stop smbd nmbd winbind

    # sudo systemctl disable smbd nmbd winbind



    # samba-tool domain provision --server-role=dc --use-rfc2307 --interactive`

    Realm [LANATHOME.ORG]:  `

    Domain [LANATHOME]:  `

    Server Role (dc, member, standalone) [dc]:  `

    DNS backend (SAMBA_INTERNAL, BIND9_FLATFILE, BIND9_DLZ, NONE) [SAMBA_INTERNAL]:  `

    DNS forwarder IP address (write 'none' to disable forwarding) [192.168.124.1]:  `

    Administrator password: `







## Samba AD DC


    # samba-tool dns zonecreate samba-dc1.lanathome.org  lanathome.org -U Administrator`


    # samba-tool dns add samba-dc1.lanathome.org lanathome.org demo A 192.168.124.99 -U administrator`


    root@samba-dc1:~# nslookup demo.lanathome.org
    Server:		192.168.124.41  
    Address:	192.168.124.41#53
    
    Name:	demo.lanathome.org
    Address: 192.168.124.99


## /etc/samba/smb.conf

look at where is located your Samba configuration file


    # smbd -b | grep "CONFIGFILE"
       CONFIGFILE: /etc/samba/smb.conf

then edit it

    # vi /etc/samba/smb.conf
    # Global parameters
    [global]
    	dns forwarder = 192.168.124.1
            multicast dns register = yes
            allow dns updates = nonsecure
    	netbios name = SAMBA-DC1
    	realm = LANATHOME.ORG
    	server role = active directory domain controller
    	workgroup = LANATHOME
    	idmap_ldb:use rfc2307 = yes
    
    [sysvol]
    	path = /var/lib/samba/sysvol
    	read only = No
    
    [netlogon]
    	path = /var/lib/samba/sysvol/lanathome.org/scripts
    	read only = No
    
    [smbshare1]
        comment = Samba share smbshare1
        path = /smbshare1
        read only = no
        browsable = yes
        map acl inherit = yes
        inherit acls = yes
    
    [smbshare2]
        comment = Samba share smbshare2
        path = /smbshare1
        read only = no
        browsable = yes
    

## reload configuration

    # smbcontrol all reload-config


## restart samba.service

    # systemctl stop samba.service
    # systemctl start samba.service



## ACL

first, make sure you've enable ACL

    [smbshare1]
        comment = Samba share smbshare1
        path = /smbshare1
        read only = no
        browsable = yes
        map acl inherit = yes
        inherit acls = yes






then you can setup ACL

    # getfacl /smbshare1/
    getfacl: Removing leading '/' from absolute path names
    # file: smbshare1/
    # owner: root
    # group: root
    user::rwx
    group::r-x
    other::r-x

    # setfacl -m user:"LANATHOME.ORG\smbuser1":rx /smbshare1/
    
    # setfacl -m user:"LANATHOME.ORG\smbuser2":rwx /smbshare1/


    # getfacl /smbshare1/
    getfacl: Removing leading '/' from absolute path names
    # file: smbshare1/
    # owner: root
    # group: root
    user::rwx
    user:LANATHOME\\smbuser1:r-x
    user:LANATHOME\\smbuser2:rwx
    group::---
    mask::rwx
    other::---
    


