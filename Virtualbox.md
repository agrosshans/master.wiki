# VirtualBox



# list virtualbox vm
>VBoxManage list vms            

or

>VBoxManage list runningvms             

# start virtualbox vm
>VBoxManage startvm  centos7-1 --type headless

# stop virtualbox vm
>VBoxManage controlvm centos7-1 poweroff         

or

>VBoxManage controlvm centos7-1 acpipowerbutton         

# remove virtualbox vm
>VBoxManage unregistervm centos7-1 --delete




## VirtualBox Guest Additions 

the install may requires some additional packages

> \# yum -y install dkms binutils gcc make patch libgomp glibc-headers glibc-devel kernel-headers  

> \# yum -y install kernel-devel        


from the VM get the latest updates

> \# yum -y update        


then reboot


> \# shutdown -h now            



in VirtualBox under settings / devices create an empty optical device

in VirtualBox from the device menu select "Insert Guest Addition image"

from the VM mount the CD-ROM

> \# mount /dev/cdrom /media           

> \# cd /media ; ./VBoxLinuxAdditions.run            
> Verifying archive integrity... All good.       
> Uncompressing VirtualBox 5.1.22 Guest Additions for Linux...........          
> VirtualBox Guest Additions installer           
> Removing installed version 5.1.22 of VirtualBox Guest Additions...          
> Copying additional installer modules ...          
> Installing additional modules ...              
> vboxadd.sh: Starting the VirtualBox Guest Additions.             


make sure the Guest Additions were properly installed with

> \# modprobe vboxguest           



## VirtualBox Shared Folders

IE.            
FOLDER PATH: /Users/grosshaa/puppet-developer/vagrant            
FOLDER NAME: vagrant (WITHOUT /)           
SELECT "MAKE PERMANENT"           

IF USING VAGRANT THEN USE SOMETHING LIKE:        

>     puppet.vm.synced_folder ".", "/vagrant", type: "virtualbox"         


in /etc/fstab add lines:

> puppet_code             /puppet_code    vboxsf  defaults        0 0          
> puppet_puppetserver     /puppet_puppetserver   vboxsf  defaults        0 0          
> vagrant     /vagrant   vboxsf  defaults        0 0      

> \# mkdir /puppet_code           
> \# mkdir /puppet_puppetserver         

> \# mount -a         

> \# df -kF vboxsf        