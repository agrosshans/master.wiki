# spacewalk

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

## kickstart bare-metal server

## kickstart VirtualBox VMs

modify the boot order:
  >VBoxManage modifyvm centos7-2 --boot1 dvd --boot2 disk     

boot on dvd iso CentOS-7-1611



use ks=http://spacewalk.lanathome.com/ks/cfg/org/1/label/CentOS-7-1708


