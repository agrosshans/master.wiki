## REDHAT 7:: configure ldap auth


### ensure SELINUX is set to permissive

> vi /etc/selinux/config           

### ensure internal dns server for lanathome is configured

> vi /etc/resolv.conf             

> search lanathome.com        
> nameserver 192.168.1.13             

### install necessary packages

> yum install -y openldap-clients nss-pam-ldapd           

### run authconfig to configure ldap authentication

> authconfig --enableforcelegacy --update           
> authconfig --enableldap --enableldapauth --ldapserver=openldap.lanathome.com --ldapbasedn=dc=lanathome,dc=com --update             

> authconfig --enablemkhomedir --update        
> authconfig --enableldaptls --update           

### 2x check /etc/openldap/ldap.conf 

> cat /etc/openldap/ldap.conf          
>           
>          
>TLS_CACERTDIR /etc/openldap/cacerts          
>            
>\# Turning this off breaks GSSAPI used with krb5 when rdns = false            
>SASL_NOCANON	on           
>URI ldap://openldap.lanathome.com             
>BASE dc=lanathome,dc=com          


### install cert

get /etc/ssl/certs/cacert.pem from openldap and copy it under /etc/openldap/cacerts



> cd /etc/openldap/cacerts       
> /etc/pki/tls/misc/c_hash /etc/openldap/cacerts/cacert.pem         
> 430f80aa.0 => /etc/openldap/cacerts/cacert.pem   

             
> ls -tlr           
>total 4            
>-rw-r--r--. 1 root root 1070 Nov 11 16:39 cacert.pem                         
> ln -s cacert.pem 430f80aa.0              

and finally bounce nscd
> systemctl restart nscd        