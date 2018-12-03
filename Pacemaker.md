# Pacemaker

### install


### start / stop

>\# systemctl start pacemaker         
>\# systemctl stop pacemaker             
>\# pcs status               

### configuration

Explore the Existing Configuration:

>\# pcs cluster cib        


### debug
>\# pcs resource disable \<lvm resource\>           
>\# pcs resource debug-start \<lvm resource\>            

