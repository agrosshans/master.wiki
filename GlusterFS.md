# GlusterFS


install necessary packages:

>\# yum install yum install iscsi-initiator-utils           


Now it’s time to set up your client.

Discover your targets. the target IP address is 192.168.1.36


>\# iscsiadm --mode discovery --type sendtargets --portal 192.168.1.36        

Login to your target session.

>\# iscsiadm --mode node --target iqn.2000-01.com.synology:synology.Target-2.92aa70a061 --portal 192.168.1.36:3260 -o new            

>\# iscsiadm --mode node --target iqn.2000-01.com.synology:synology.Target-2.92aa70a061 --portal 192.168.1.36:3260 -n discovery.sendtargets.use_discoveryd -v Yes           
 
>\# iscsiadm --mode node --target iqn.2000-01.com.synology:synology.Target-2.92aa70a061 --portal 192.168.1.36:3260 -n discovery.sendtargets.discoveryd_poll_inval -v 30                         

You should have a new SCSI disk. You will see it created in /var/log/messages. You will see it in lsblk.


You can send I/O to it:

>\# dd if=/dev/zero of=/dev/sdb bs=4K count=100                  


To list active iSCSI connection:

>\# iscsiadm -m session           
>tcp: [1] 192.168.1.36:3260,1 iqn.2000-01.com.synology:synology.Target-2.92aa70a061 (non-flash)          


To tear down your iSCSI connection:

>\# iscsiadm -m node -T iqn.2000-01.com.synology:synology.Target-2.92aa70a061 -p 192.168.1.36 -u          
>Logging out of session [sid: 1, target: iqn.2000-01.com.synology:synology.Target-2.92aa70a061, portal: 192.168.1.36,3260]              
>Logout of [sid: 1, target: iqn.2000-01.com.synology:synology.Target-2.92aa70a061, portal: 192.168.1.36,3260] successful.              

>\# iscsiadm -m session          
>iscsiadm: No active sessions.          



Configuring the iSCSI service to start automatically

>\# systemctl enable iscsi        

>\# systemctl enable iscsid          

Automatic iSCSI target discovery and login (persistent across subsequent reboots)

>\# vi /etc/iscsi/iscsid.conf          

change:

>node.startup = automatic             

>node.session.timeo.replacement_timeout = 15            


