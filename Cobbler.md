# Cobbler

### Cobbler Quickstart Guide
[http://cobbler.github.io/manuals/quickstart/](http://cobbler.github.io/manuals/quickstart/)


### webui
https://cobbler/cobbler_web/

    username: cobbler
    password: 4******!


### DHCP Management and DHCP Server Template

>vi /etc/cobbler/dhcp.template
>subnet 192.168.56.0 netmask 255.255.255.0 {
>     option routers             192.168.56.5;
>     option domain-name-servers 192.168.56.1;
>     option subnet-mask         255.255.255.0;
>     range dynamic-bootp        192.168.56.101 192.168.56.156;


### import a distro

look for an distro iso:

_here I have an iso stored on a cifs share:_

>mkdir /mnt/smb
>mount.cifs //192.168.1.254/Disque\ dur /mnt/smb/ -o user=ngr,uid=10001,gid=5001,rw


>mkdir /mnt/cdrom
>mount -t iso9660 -o loop,ro /mnt/smb/CentOS-7-x86_64-NetInstall-1503/CentOS-7-x86_64-NetInstall-1503.iso /mnt/cdrom/


>cobbler import --name=CentOS-7 --arch=x86_64 --path=/mnt/smb/CentOS-7-x86_64-NetInstall-1503/