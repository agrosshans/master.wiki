# Pacemaker

### install


### start / stop

An alternative to using the pcs cluster start --all command is to issue either of the below command sequences on each node in the cluster separately:

>\# pcs cluster start          
Starting Cluster...
or

>\# systemctl start corosync.service            
>\# systemctl start pacemaker.service           
  

>\# pcs status               


If you find Pacemaker Resource always stopped you then have to run:

>\# pcs property set stonith-enabled=false         



Moving a Resource from its Current Node

>\# pcs resource move resource_id [destination_node]            



### configuration

Explore the existing configuration:

>\# pcs cluster cib        

Modify existing configuration:

>\# pcs cluster cib cib20181204.txt        
>\# vi cib20181204.txt        
>\# pcs cluster verify cib20181204.txt               
>\# pcs cluster cib-push cib20181204.txt                
        

Set up fence

pcs stonith create scsi fence_scsi pcmk_host_list="node3.lanathome.com node4.lanathome.com" \
pcmk_reboot_action="off" meta provides="unfencing" --force



Configure VG and LV:

>\# vi /etc/lvm/lvm.conf            

add the existing VGs under volume_list:

ie.  

> volume_list = [ "centos_node3", "oracle-vg", "oradb1-vg" ]         

>\# dracut -H -f /boot/initramfs-``uname -r``.img ``uname -r``      

>\# shutdown -r now          


>\# vgs      
  VG           # PV #LV #SN Attr   VSize   VFree 
  centos_node3   1   2   0 wz--n- <15.00g     0 
  oracle-vg      1   1   0 wz--n- <20.00g <8.00g
  oradb1-vg      1   0   0 wz--n-  <6.00g <6.00g

>\# lvcreate -a y -L 1g -n oradb1-arch oradb1-vg          
  Logical volume "oradb1-arch" created.

>\# lvcreate -a y -L 1g -n oradb1-db oradb1-vg         
  Logical volume "oradb1-db" created.

>\# lvcreate -a y -L 1g -n oradb1-backup oradb1-vg         
  Logical volume "oradb1-backup" created.         

Deactivate VG

>\# vgchange -v --activate n oradb1-vg       

Activate VG

>\# vgchange -v --activate y oradb1-vg         

Create a new LV

>\# lvcreate --addtag pacemaker -L +8G -n oradb1-arch oradb1-vg --config 'activation { volume_list = [ "@pacemaker" ] }'             
>  Logical volume "oradb1-arch" created.               

and finally deactivate the VG again

>\# vgchange -v --activate n oradb1-vg     


### manage constraints

> [root@node3 ~]# pcs constraint
Location Constraints:
  Resource: oracle-vg
    Enabled on: node3.lanathome.com (score:INFINITY) (role: Started)
  Resource: oradb1
    Enabled on: node3.lanathome.com (score:INFINITY) (role: Started)
  Resource: oradb1-nic
    Enabled on: node3.lanathome.com (score:INFINITY) (role: Started)
  Resource: scsi
    Enabled on: node3.lanathome.com (score:INFINITY) (role: Started)
Ordering Constraints:
  start oradb1-vg then start oradb1-arch (kind:Mandatory)
  start oradb1-vg then start oradb1-backup (kind:Mandatory)
  start oracle-vg then start oradb1-fs-oracle (kind:Mandatory)
Colocation Constraints:
Ticket Constraints:
> 

### logging

>
\# tail -f /var/log/pacemaker.log 
Dec 08 07:24:49 [20446] node4.lanathome.com pacemakerd:     info: mcp_read_config:	Reading configure for stack: corosync
Dec 08 07:24:49 [20446] node4.lanathome.com pacemakerd:   notice: crm_add_logfile:	Switching to /var/log/cluster/corosync.log
Dec 08 19:09:51 [2414] node4.lanathome.com pacemakerd:     info: crm_log_init:	Changed active directory to /var/lib/pacemaker/cores
Dec 08 19:09:51 [2414] node4.lanathome.com pacemakerd:     info: get_cluster_type:	Detected an active 'corosync' cluster
Dec 08 19:09:51 [2414] node4.lanathome.com pacemakerd:     info: mcp_read_config:	Reading configure for stack: corosync
Dec 08 19:09:51 [2414] node4.lanathome.com pacemakerd:   notice: crm_add_logfile:	Switching to /var/log/cluster/corosync.log
Dec 08 19:30:42 [3960] node4.lanathome.com pacemakerd:     info: crm_log_init:	Changed active directory to /var/lib/pacemaker/cores
Dec 08 19:30:42 [3960] node4.lanathome.com pacemakerd:     info: get_cluster_type:	Detected an active 'corosync' cluster
Dec 08 19:30:42 [3960] node4.lanathome.com pacemakerd:     info: mcp_read_config:	Reading configure for stack: corosync
Dec 08 19:30:42 [3960] node4.lanathome.com pacemakerd:   notice: crm_add_logfile:	Switching to /var/log/cluster/corosync.log
>                    
            

>
\# tail -f  /var/log/cluster/corosync.log
[3946] node4.lanathome.com corosyncinfo    [QB    ] withdrawing server sockets
[3946] node4.lanathome.com corosyncnotice  [SERV  ] Service engine unloaded: corosync configuration map access
[3946] node4.lanathome.com corosyncinfo    [QB    ] withdrawing server sockets
[3946] node4.lanathome.com corosyncnotice  [SERV  ] Service engine unloaded: corosync configuration service
[3946] node4.lanathome.com corosyncinfo    [QB    ] withdrawing server sockets
[3946] node4.lanathome.com corosyncnotice  [SERV  ] Service engine unloaded: corosync cluster closed process group service v1.01
[3946] node4.lanathome.com corosyncinfo    [QB    ] withdrawing server sockets
[3946] node4.lanathome.com corosyncnotice  [SERV  ] Service engine unloaded: corosync cluster quorum service v0.1
[3946] node4.lanathome.com corosyncnotice  [SERV  ] Service engine unloaded: corosync profile loading service
[3946] node4.lanathome.com corosyncnotice  [MAIN  ] Corosync Cluster Engine exiting normally
>                   

### debug
>\# pcs resource disable \<lvm resource\>           
>\# pcs resource debug-start \<lvm resource\>            

### know issues

>
[root@node4 ~]# pcs status
Cluster name: oradb1
Stack: corosync
Current DC: node3.lanathome.com (version 1.1.18-11.el7_5.3-2b07d5c5a9) - partition with quorum
Last updated: Sat Dec  8 19:15:50 2018
Last change: Sat Dec  8 08:42:12 2018 by hacluster via cibadmin on node3.lanathome.com

2 nodes configured
9 resources configured

Online: [ node3.lanathome.com node4.lanathome.com ]

Full list of resources:

 Resource Group: oradb1
     oradb1-nic	(ocf::heartbeat:IPaddr):	Started node4.lanathome.com
     oracle-vg	(ocf::heartbeat:LVM):	Started node4.lanathome.com
     oracle-fs-homedba	(ocf::heartbeat:Filesystem):	Started node4.lanathome.com
     oradb1-vg	(ocf::heartbeat:LVM):	Started node4.lanathome.com
     oradb1-fs-oracle	(ocf::heartbeat:Filesystem):	Started node4.lanathome.com
     oradb1-arch	(ocf::heartbeat:Filesystem):	Started node4.lanathome.com
     oradb1-backup	(ocf::heartbeat:Filesystem):	Started node4.lanathome.com
     oradb1-db	(ocf::heartbeat:Filesystem):	Started node4.lanathome.com
 scsi	(stonith:fence_scsi):	Started node3.lanathome.com

Failed Actions:
* oradb1-vg_monitor_10000 on node3.lanathome.com 'unknown error' (1): call=841, status=Timed Out, exitreason='',
    last-rc-change='Sat Dec  8 09:27:52 2018', queued=0ms, exec=0ms
* oracle-vg_monitor_10000 on node3.lanathome.com 'unknown error' (1): call=817, status=Timed Out, exitreason='',
    last-rc-change='Sat Dec  8 09:27:51 2018', queued=0ms, exec=0ms
>                

[https://access.redhat.com/solutions/3110711](https://access.redhat.com/solutions/3110711)


Issue
LVM resource monitor operations timeout with unknown error (1)
These errors lead to fencing and failover with no indication of the problem
Why is the error unknown?
How can I determine what caused the error?

Resolution
Update to resource-agents-4.1.1-12.el7 or later which has new volume_group_check_only parameter for lvm resource agent.
The lvm resource agent now supports the volume_group_check_only parameter. When this parameter is set, only the volume group is checked when running a monitoring operation. Setting this parameter can be used to avoid timeouts with tagged volumes.

>\# yum update resource-agents         
>\# pcs resource update oracle-vg volume_group_check_only=True            
>\# pcs resource update oradb1-vg volume_group_check_only=True              

WARNING: This parameter should be used only when you have issues with timeouts, and when you must use the lvm resource agent and not the LVM-activate agent.

