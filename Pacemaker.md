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

             
### debug
>\# pcs resource disable \<lvm resource\>           
>\# pcs resource debug-start \<lvm resource\>            

