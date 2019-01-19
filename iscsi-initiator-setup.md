# iscsi initiator setup


### install necessary packages:

>
    yum install iscsi-initiator-utils iscsi-initiator-utils-iscsiuio device-mapper-multipath-libs -y
>

### Discover the target:

>
     iscsiadm --mode discoverydb --type sendtargets --portal 192.168.1.36 --discover
     192.168.1.36:3260,1 iqn.2000-01.com.synology:synology.Target-1.92aa70a061
     [fe80::211:32ff:fe6d:baee]:3260,1 iqn.2000-01.com.synology:synology.Target-1.92aa70a061
     192.168.1.36:3260,1 iqn.2000-01.com.synology:synology.Target-2.92aa70a061
     [fe80::211:32ff:fe6d:baee]:3260,1 iqn.2000-01.com.synology:synology.Target-2.92aa70a061
>

### Log in to the target with the target IQN you discovered:

>
    iscsiadm --mode node --targetname iqn.2000-01.com.synology:synology.Target-2.92aa70a061 --portal 192.168.1.36 
    --login
    Logging in to [iface: default, target: iqn.2000-01.com.synology:synology.Target-2.92aa70a061, portal: 
    192.168.1.36,3260] (multiple)
    Login to [iface: default, target: iqn.2000-01.com.synology:synology.Target-2.92aa70a061, portal: 
    192.168.1.36,3260] successful.
>

### Find the iSCSI disk name

>
	grep "Attached SCSI" /var/log/messages
	Jan 19 07:25:13 ose39-node03 kernel: sd 0:0:1:0: [sdb] Attached SCSI disk
	Jan 19 07:25:13 ose39-node03 kernel: sd 0:0:0:0: [sda] Attached SCSI disk
	Jan 19 06:56:09 ose39-node03 kernel: sd 2:0:0:0: [sda] Attached SCSI disk
	Jan 19 06:56:09 ose39-node03 kernel: sd 2:0:1:0: [sdb] Attached SCSI disk
	Jan 19 07:37:49 ose39-node03 kernel: sd 33:0:0:1: [sdc] Attached SCSI disk
>

### List the disk

>
	fdisk -l

	Disk /dev/sda: 8589 MB, 8589934592 bytes, 16777216 sectors
	Units = sectors of 1 * 512 = 512 bytes
	Sector size (logical/physical): 512 bytes / 512 bytes
	I/O size (minimum/optimal): 512 bytes / 512 bytes
	Disk label type: dos
	Disk identifier: 0x000b2638

	   Device Boot      Start         End      Blocks   Id  System
	/dev/sda1   *        2048    16777215     8387584   83  Linux

	Disk /dev/sdb: 53.7 GB, 53687091200 bytes, 104857600 sectors
	Units = sectors of 1 * 512 = 512 bytes
	Sector size (logical/physical): 512 bytes / 512 bytes
	I/O size (minimum/optimal): 512 bytes / 512 bytes


**	Disk /dev/sdc: 107.4 GB, 107374182400 bytes, 209715200 sectors**
	**Units = sectors of 1 * 512 = 512 bytes**
	**Sector size (logical/physical): 512 bytes / 512 bytes**
	**I/O size (minimum/optimal): 512 bytes / 512 bytes**
>