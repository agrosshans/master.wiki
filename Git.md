> 
# working with Git

## 

> sudo git config --global user.name "agrosshans"     
> sudo git config --global user.email "aurelien.grosshans@gmail.com"      
> cd /etc/puppet/environments/production/    
> sudo git init     
> sudo git add .           
> sudo git commit -m "Initial commit"      
> sudo git log        
> commit 9bd750a5f1db20b72176d9a15b3360594f4ac952       
> Author: agrosshans <aurelien.grosshans@gmail.com>              
> Date:   Mon Jun 26 16:11:35 2017 -0400          
>          
>    Initial commit             


> sudo vi LocalSettings.erb           

_remove some lines here_

> sudo git add .            
> sudo git commit -m "removal of db user,pass LocalSettings.erb"        
> sudo git log         
> sudo git revert --no-edit 274c226340120f1fb43de988492a573b32d5e87a            
> sudo git log        



## Recovering from Uncommitted Mistakes
