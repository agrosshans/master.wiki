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

### configuration

Explore the Existing Configuration:

>\# pcs cluster cib        

Set up fence

pcs stonith create scsi fence_scsi pcmk_host_list="node3.lanathome.com node4.lanathome.com" \
pcmk_reboot_action="off" meta provides="unfencing" --force
               
### debug
>\# pcs resource disable \<lvm resource\>           
>\# pcs resource debug-start \<lvm resource\>            

