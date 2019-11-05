# spacewalk

>VBoxManage startvm "spacewalk" --type headless          
>ssh root@spacewalk          

url: [https://spacewalk.lanathome.com/rhn/Login.do](https://spacewalk.lanathome.com/rhn/Login.do)


## install


## start/stop

>spacewalk-service start | stop | restart        


## create channel

## manage repo
### sync repo
>[root@spacewalk sf_cdrom]# /usr/bin/spacewalk-repo-sync --list
>11:06:31 ======================================
>11:06:31 |   Channel Label   |   Repository   |
>11:06:31 ======================================
>11:06:31 centos-7-1708 | http://ftp.pasteur.fr/mirrors/CentOS/7/os/x86_64/
>11:06:31 centos-7-x86_64-1708-updates | http://ftp.pasteur.fr/mirrors/CentOS/7.4.1708/updates/x86_64/
>11:06:31 centos-6-x86_64-1305 | http://ftp.pasteur.fr/mirrors/CentOS/6.9/os/x86_64/
>11:06:31 centos-7-1611 | http://vault.centos.org/7.3.1611/os/x86_64/
>11:06:31 centos-7-updates-x86_64-1708 | http://ftp.pasteur.fr/mirrors/CentOS/7.4.1708/updates/x86_64/
>11:06:31 centos-7-with-tools | No repository set
>11:06:31 kickstart-centos7 | No repository set
>11:06:31 oracle-java | No repository set

>[root@spacewalk sf_cdrom]# /usr/bin/spacewalk-repo-sync -c centos-7-1708 --with-kickstart       

>[root@spacewalk sf_cdrom]# /usr/bin/spacewalk-repo-sync -c centos-7-updates-x86_64-1708
>11:07:20 ======================================
>11:07:20 | Channel: centos-7-updates-x86_64-1708
>11:07:20 ======================================
>11:07:20 Sync of channel started.
>11:07:22 Repo URL: http://ftp.pasteur.fr/mirrors/CentOS/7.4.1708/updates/x86_64/


## manage kickstart

kickstart files are located under /var/lib/rhn/kickstarts/wizard


## Registering Clients

Instructions for registering client systems you wish to manage with Spacewalk 2.8.

[RegisteringClients](https://github.com/spacewalkproject/spacewalk/wiki/RegisteringClients)

## manage errata

[http://cefs.steve-meier.de/](http://cefs.steve-meier.de/)


>cd /var/spacewalk/errata       

Download the latest errata XML file HERE (uncompressed) or bz2 compressed (last updated: March 10, 2018)

>wget http://cefs.steve-meier.de/errata.latest.xml      

Download the latest Red Hat OVAL file HERE (optional)

>wget https://www.redhat.com/security/data/oval/com.redhat.rhsa-all.xml      

Download the errata-import.tar script HERE or the included script HERE

>wget https://github.com/stevemeier/cefs/raw/master/errata-import.pl        

Extract the downloaded tarball in an empty directory (tar xf errata-import.tar)

>tar xf errata-import.tar       


Make the main script executeable (chmod 755 errata-import.pl)

>chmod 755 errata-import.pl           

Run the script and follow the instructions (./errata-import.pl)

>export SPACEWALK_USER='admin'            

>export SPACEWALK_PASS='4*****!'           

>./errata-import.pl --server spacewalk.lanathome.com --errata errata.latest.xml        
>INFO: Server is running API version 20              
>INFO: API version 20 is supported              
>INFO: Authentication successful              
>INFO: Loading errata XML              
>INFO: Getting server inventory              
>INFO: Checking for unpublished errata              
>INFO: Scanning channel CentOS-7-x86_64-1708 updates              
>INFO: Scanning channel Oracle Java              
>INFO: Scanning channel CentOS-7-1708              
>INFO: Scanning channel kickstart Centos 7              
>INFO: Scanning channel CentOS-7-x86_64-1611 updates              
>INFO: Scanning channel CentOS-7-1611              
>INFO: Scanning channel CentOS 7.4.1708 updates              
>INFO: Scanning channel Centos 7 with Tools              
>INFO: Scanning channel CentOS 6.9 Base - X86-64              
>NOTICE: Skipping errata CEBA-2011:1778 (CentOS libvirt Update) -- No packages found              
>NOTICE: Skipping errata CEBA-2011:1779 (CentOS selinux-policy Update) -- No packages found              
>INFO: Creating errata for CEBA-2012:0043 (CentOS ncompress Update) (1 of 3)                            
>INFO: Adding issue date to CEBA-2012:0043              
>...                          
>INFO: Errata created: 2119       
>INFO: Errata updated: 0              
>INFO: Errata have been created but NOT published!              
>INFO: Please go to: Errata -> Manage Errata -> Unpublished to find them              
>INFO: If you want to publish them please delete the unpublished Errata and run this script again              
>INFO: with the --publish parameter              

### Performing an Offline Backup
The following procedure describes how to back up an embedded Red Hat Satellite server database.
Procedure 3.2.

To Create an Offline Backup:

Change to the root user, and run the following command to stop the Satellite server:
> rhn-satellite stop             

Run the following command to create the backup:
> db-control backup DIRECTORY             

Replace DIRECTORY with the absolute path to the location where you want to store your database backup. This process will take several minutes.

When the backup is complete, run the following command to restart the Satellite server:

> rhn-satellite start              

Copy the backup to another system using rsync or another file-transfer utility. Red Hat strongly recommends scheduling the backup process automatically using cron jobs. For instance, back up the system at 03:00 and then copy the backup to the separate repository (partition, disk, or system) at 06:00.
Postgres backup and restore

### Restoring the Database

Use the db-control restore command to restore embedded databases from backup. Before you attempt to restore a database, you need to shut down the database and any related services.
Procedure 3.3. To Restore an Embedded Database from a Backup:

Run the following command to stop all of the Red Hat Satellite services:

> rhn-satellite stop            

Run the following command, including the directory containing the backup, to begin the restoration. Ensure that you replace directory with the absolute path to the location that contains the backup. This process will verify the contents of the backup before restoring the database. The process will take several minutes.

> db-control restore directory            

This not only restores the embedded database but first verifies the contents of the backup directory using checksums.
After the restoration is complete, restart the database and related services:

> rhn-satellite start          

Regardless of whether you are backing up an external or embedded database, when the database is restored from a backup, you should schedule the restoration of search indexes the next time the rhn-search service is started:

> service rhn-search cleanindex                


### cobbler commands:

list system defined in cobbler:

> cobbler system list         


add system to cobbler:

> cobbler system add --profile=centos7-1810:1:LANATHOME --name=centos7-1.lanathome.com —hostname=centos7-1.lanathome.com --interface=ens192 --ip-address=192.168.1.101 --mac=08:00:27:04:3C:9F    

> cobbler system add --profile=centos7-1810:1:LANATHOME --name=centos7-2.lanathome.com --hostname==centos7-2.lanathome.com --interface=ens192 --ip-address=192.168.1.102 --mac=08:00:27:D4:CB:E2                 

or

> cobbler system add --profile=centos8-1905:1:LANATHOME --name=docker01.lanathome.com --hostname=docker01.lanathome.com --interface=enp0s3 --ip-address=192.168.1.75 \
--name-servers=192.168.1.36 --name-servers-search=lanathome.com --redhat-management-key=1-81a22a5adc9204ed1a3976670c388574 \
--redhat-management-server=spacewalk.lanathome.com --mac=08:00:27:83:2C:24              


generate iso

> cobbler buildiso --profile=centos7-1810:1:LANATHOME --systems=centos7-2.lanathome.com --iso=/var/cache/cobbler/centos7-2.iso   


retrieve kickstart file

> cobbler profile list             
> cobbler profile report --name=centos7-1804:1:LANATHOME                

> cat /var/lib/rhn/kickstarts/wizard/centos7-1804--1.cfg        


### Enable Configuration Management 

to Enable Configuration Management go to Configuration - Systems - Target Systems and then select the targeted hosts.


![spacewalk-configuration-mgmt.png](http://agrosshans.free.fr/images/wiki/spacewalk-configuration-mgmt.png)
then from the *newly* configured managed hosts:

Install the following packages from epel:

    > yum install epel-release -y

    > yum -y install rhn-client-tools rhn-check rhn-setup rhnsd m2crypto yum-rhn-plugin osad rhncfg-actions rhncfg-management                  

Run rhn_check to complete pending rhncfg-* package installs:

    > rhn_check        

Run the following command: rhn-actions-control --enable-all

    > rhn-actions-control --enable-all              




### common issue

Error:
When I tried to install a CentOS 7 server via pxe/netboot I encountered the following error:

ValueError: new value non-existent xfs filesystem is not valid as a default fs type
 
Pane is dead

>Solution:
>Use kernel, initrd and distribution files of the same release/update version.


Error:

https://bugzilla.redhat.com/show_bug.cgi?id=1595369

Steps to Reproduce:
1. Create a VM with 1GB ram, using the latest rhel 7.5
2. Fails when grabbing stage2


>Actual results:              
> 93  342M   93  319M    0     0  4955k      0  0:01:10  0:01:06  0:00:04 3326k          
>[  117.030748] dracut-initqueue[629]: curl: (23) Failed writing body (10176 != 16176)         
>[  118.551988] dracut-initqueue[629]: mount: wrong fs type, bad option, bad superblock on /dev/loop0,        
>[  118.553728] dracut-initqueue[629]:        missing codepage or helper program, or other error           
>[  118.557054] dracut-initqueue[629]:        In some cases useful info is found in syslog - try           
>[  118.558610] dracut-initqueue[629]:        dmesg | tail or so          
>[  118.572160] dracut-initqueue[629]: umount: /run/initramfs/squashfs: not mounted       
>[  118.607805] dracut-initqueue[629]: /lib/anaconda-lib.sh: line 110: printf: write error: No space left on        
> device                 


Expected results:
Successful installation. 

Additional info:
Succeeds when using 1.5+ GB ram.


### kickstart a host

## kickstart bare-metal server

1. boot from the minimal iso. it must be the same as the kickstart OS version (ie. 1810)
2. check the boot order and ensure cdrom is first
2. go to edit mode and then edit the line as follow:

![kickstart_a_host.png](http://agrosshans.free.fr/images/wiki/kickstart_a_host.png)

> ks=https://spacewalk.lanathome.com/ks/cfg/org/1/label/CentOS-7-1810 hostname=<hostname> ip=xxx.xxx.xxx.xxx                      


