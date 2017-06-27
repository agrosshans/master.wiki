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
> commit 274c226340120f1fb43de988492a573b32d5e87a      
> Author: agrosshans <aurelien.grosshans@gmail.com>     
> Date:   Mon Jun 26 16:30:31 2017 -0400       
>      
>    removal of db user,pass LocalSettings.erb     




> sudo git revert --no-edit 274c226340120f1fb43de988492a573b32d5e87a            

> sudo git log        
> commit 42f3721e9e129786aff64b97714354ff7ea0bc0a    
> Author: agrosshans <aurelien.grosshans@gmail.com>     
> Date:   Mon Jun 26 16:33:10 2017 -0400      
>      
>    Revert "removal of db user,pass LocalSettings.erb"         
>        
>    This reverts commit 274c226340120f1fb43de988492a573b32d5e87a.       
>     


> sudo vi LocalSettings.erb       

_previously removed lines have been restored_


## Recovering from Uncommitted Mistakes (before a commit)

Finding Out What Changed        
Git will show what changed since the last commit      
> sudo git diff HEAD      

Reverting to the last Commit      
Performing a hard reset will undo any changes made since the last commit
> sudo git reset HEAD --hard        


> cd /etc/puppet/environments/production/        
> sudo vi LocalSettings.erb      

_remove some lines here_

> sudo git diff      
> diff --git a/modules/mediawiki/templates/LocalSettings.erb b/modules/mediawiki/templates/LocalSettings.erb     
> index 33fcc87..d220914 100644        
> --- a/modules/mediawiki/templates/LocalSettings.erb         
> +++ b/modules/mediawiki/templates/LocalSettings.erb          
> @@ -55,8 +55,6 @@ $wgEmailAuthentication = true;         
>  $wgDBtype = "mysql";          
>  $wgDBserver = "<%= wikidbserver %>";        
>  $wgDBname = "<%= wikidbname %>";          
> **-$wgDBuser = "<%= wikidbuser %>";**         
> **-$wgDBpassword = "<%= wikidbpassword %>";**                   
>  \# MySQL specific settings        
>  $wgDBprefix = "";


> sudo git reset HEAD --hard            
> HEAD is now at 42f3721 Revert "removal of db user,pass LocalSettings.erb"         





create a new repository on the command line

> echo "# Jenkins" >> README.md           
> git init              
> git add README.md           
> git commit -m "first commit"              
> git remote add origin https://github.com/agrosshans/Jenkins.git           
> git push -u origin master         



push an existing repository from the command line

> git remote add origin https://github.com/agrosshans/Jenkins.git          
> git push -u origin master           


