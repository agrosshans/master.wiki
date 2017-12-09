# SVN

### tutoriel

[https://dev.nozav.org/intro_svn.html](https://dev.nozav.org/intro_svn.html)



### Opérations

**import**
L'import est l'opération inverse du checkout. Elle consiste à placer dans le dépôt des fichiers locaux déjà existants pour y créer un nouveau projet. Cette opération ne se fait en général qu'une fois par projet.

>$ cd /Users/grosshaa/.ansible/roles/openldap-lanathome       
>$ svn import svn://ngr@192.168.1.36/ansible/openldap-lanathome --username ngr       


**checkout**
Le checkout est l'opération qui consiste à récupérer pour la première fois les fichiers déjà existant au sein d'un projet du dépôt. Cette opération ne se fait en général qu'une fois par projet.

Le résultat est une copie de travail.


>$ cd /Users/grosshaa/svn/ansible/openldap-lanathome         
>$ svn co . svn://ngr@192.168.1.36/ansible/openldap-lanathome --username ngr          



**update**
L'update consiste à synchroniser la copie de travail locale avec le dépôt en récupérant la dernière version des fichiers du dépôt.

C'est à cette occasion que des conflits de version peuvent apparaître.


>$ cd /Users/grosshaa/svn/ansible       
>$ svn up       


**commit**
Un commit est l'opération inverse d'un update. Elle consiste à mettre à jour le dépôt à partir de la copie de travail locale. Une nouvelle révision est alors créée. Un log (simple message texte contenant une description des modifications effectuées) doit être saisi à cette occasion.
À noter que pour qu'un commit soit possible, il faut que la copie de travail corresponde à la dernière version du dépôt (modifications locales exceptées). Si ce n'est pas le cas, il est nécessaire d'effectuer d'abord un update et de résoudre les conflits éventuels avant de réessayer le commit.


>$ vi provision.sh      

>$ svn commit -m "my comments"           
>Deleting       .git               
>Deleting       .vagrant            
>Deleting       Vagrantfile             
>Deleting       ansible-playbook.yml            
>Deleting       provision.sh            
>Deleting       roles            
>Committing transaction...         
>Committed revision 4.          


***Suppression d'un fichier***
Il faut utiliser svn delete :

>$ svn delete qwer          
>D         qwer               

>$ svn delete asdf         
>D         asdf             

>$ svn commit -m "deleting some files"             
>Deleting       asdf              
>Deleting       qwer            
>Committing transaction...            
>Committed revision 5.          
