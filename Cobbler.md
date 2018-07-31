# Cobbler

### Cobbler Quickstart Guide
[http://cobbler.github.io/manuals/quickstart/](http://cobbler.github.io/manuals/quickstart/)

or

![https://www.centoshowtos.org/installation/kickstart-and-cobbler/](https://www.centoshowtos.org/installation/kickstart-and-cobbler/)

### webui
https://cobbler/cobbler_web/

    username: cobbler
    password: ************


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


mount.cifs //192.168.1.254/Disque\ dur/Téléchargements/CentOS-7-x86_64-DVD-1708 /mnt/smb/ -o user=ngr,uid=10001,gid=5001,rw


>mkdir /mnt/cdrom
>mount -t iso9660 -o loop,ro /mnt/smb/CentOS-7-x86_64-DVD-1708.iso /mnt/cdrom/


>\# cobbler import --name=CentOS-7 --arch=x86_64 --path=/mnt/cdrom
>task started: 2017-11-24_023549_import
>task started (id=Media import, time=Fri Nov 24 02:35:49 2017)
>Found a candidate signature: breed=redhat, version=rhel6
>Found a candidate signature: breed=redhat, version=rhel7
>Found a matching signature: breed=redhat, version=rhel7
>Adding distros from path /var/www/cobbler/ks_mirror/CentOS-7-x86_64:
>creating new distro: CentOS-7-x86_64
>trying symlink: /var/www/cobbler/ks_mirror/CentOS-7-x86_64 -> /var/www/cobbler/links/CentOS-7-x86_64
>creating new profile: CentOS-7-x86_64
>associating repos
>checking for rsync repo(s)
>checking for rhn repo(s)
>checking for yum repo(s)
>starting descent into /var/www/cobbler/ks_mirror/CentOS-7-x86_64 for CentOS-7-x86_64
>processing repo at : /var/www/cobbler/ks_mirror/CentOS-7-x86_64
>need to process repo/comps: /var/www/cobbler/ks_mirror/CentOS-7-x86_64
>looking for /var/www/cobbler/ks_mirror/CentOS-7-x86_64/repodata/*comps*.xml
>Keeping repodata as-is :/var/www/cobbler/ks_mirror/CentOS-7-x86_64/repodata
>*** TASK COMPLETE ***
>