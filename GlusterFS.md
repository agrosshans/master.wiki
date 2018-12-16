# GlusterFS


install necessary packages:

>\# yum install yum install iscsi-initiator-utils           


Now it’s time to set up your client.

Discover your targets. the target IP address is 192.168.1.36


>\# iscsiadm --mode discovery --type sendtargets --portal 192.168.1.36        

Login to your target session.

>\# iscsiadm --mode node --targetname iqn.2000-01.com.synology:synology.Target-2.92aa70a061 --portal 192.168.1.36:3260 --login            

You should have a new SCSI disk. You will see it created in /var/log/messages. You will see it in lsblk.

`\[root@gluster01 ~]# tail /var/log/messages

Dec 15 07:40:22 gluster01 kernel: scsi 33:0:0:1: alua: device naa.60014052c1360f4d6c92d4fd0d8479d2 port group 0 rel port 1

Dec 15 07:40:22 gluster01 kernel: scsi 33:0:0:1: alua: Attached

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: Attached scsi generic sg2 type 0

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: [sdb] 209715200 512-byte logical blocks: (107 GB/100 GiB)

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: alua: transition timeout set to 60 seconds

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: alua: port group 00 state A non-preferred supports TOlUSNA

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: [sdb] Write Protect is off

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: [sdb] Write cache: enabled, read cache: enabled, supports DPO and FUA

Dec 15 07:40:22 gluster01 kernel: sd 33:0:0:1: [sdb] Attached SCSI disk

Dec 15 07:40:23 gluster01 iscsid: Connection1:0 to [target: iqn.2000-01.com.synology:synology.Target-2.92aa70a061, portal: 192.168.1.36,3260] through [iface: default] is operational now
`             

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


