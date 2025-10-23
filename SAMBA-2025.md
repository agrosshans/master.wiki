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


    root@samba-dc1:~# nslookup demo.lanathome.org`
    
    Server:		192.168.124.41
    
    Address:	192.168.124.41#53
    
    
    Name:	demo.lanathome.org
    
    Address: 192.168.124.99




