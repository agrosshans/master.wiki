Puppet::Hiera# 

> \# puppet config print hiera_config       
> /etc/puppetlabs/puppet/hiera.yaml          

> \# vi $(puppet config print hiera_config)       



> \# cd /etc/puppetlabs/code/environments/production/hieradata/      
> \# vi common.yaml           
> ---     
> motd::message: 'welcome to my system'       
> ntp::ntp:_regional_server:        
>  - 'uk.pool.ntp.org'        
>  - 'us.pool.ntp.org'             
>ntp::monitor: true            
>ntp::ntp_local_server: '192.168.1.13'         


> \# vi RedHat.yaml          
> ---       
> motd::message: 'welcome to my RedHat system' 


> \# cd /etc/puppetlabs/code/environments/production/manifests       
> \# vi site.pp        
> node default {          
>  \# This is where you can declare classes for all nodes.           
>  \# Example:            
>  \#   class { 'my_class': }             
>}          



> \#     

