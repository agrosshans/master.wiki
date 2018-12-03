# Pacemaker

### install


### start / stop

>\# systemctl start pacemaker         
>\# systemctl stop pacemaker             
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

