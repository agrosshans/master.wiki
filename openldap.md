# openldap

Installez les paquets gnutls-bin et ssl-cert :

>sudo apt install gnutls-bin ssl-cert     

Créer une clé privée pour l'autorité de certification :

>sudo sh -c "certtool --generate-privkey > /etc/ssl/private/cakey.pem"                  

Créez le modèle ou le fichier /etc/ssl/ca.info pour définir le CA :

>cn = lanathome     
>ca       
>cert_signing_key       


Créer le certificat d'autorité de certification auto-signé :

>sudo certtool --generate-self-signed --load-privkey /etc/ssl/private/cakey.pem --template /etc/ssl/ca.info --outfile /etc/ssl/certs/cacert.pem        
    
Créer une clef privée pour le serveur :

>sudo certtool --generate-privkey --bits 1024 --outfile /etc/ssl/private/ldap01_slapd_key.pem              

Replace ldap01 in the filename with your server's hostname. Naming the certificate and key for the host and service that will be using them will help keep things clear.

Créez le fichier d'informations /etc/ssl/ldap01.info contenant :

>organization = LANATHOME     
>cn = openldap.lanathome.com         
>tls_www_server        
>encryption_key          
>signing_key        
>expiration_days = 3650           

Le certificat ci-dessus est valable pendant 10 ans. Ajustez en conséquence.

Créer le certificat du serveur :

>sudo certtool --generate-certificate --load-privkey /etc/ssl/private/ldap01_slapd_key.pem --load-ca-certificate /etc/ssl/certs/cacert.pem --load-ca-privkey /etc/ssl/private/cakey.pem --template /etc/ssl/ldap01.info --outfile /etc/ssl/certs/ldap01_slapd_cert.pem                            

Adjust permissions and ownership:

>sudo chgrp openldap /etc/ssl/private/ldap01_slapd_key.pem                          
>sudo chmod 0640 /etc/ssl/private/ldap01_slapd_key.pem                                
>sudo gpasswd -a openldap ssl-cert          

Now restart slapd, since we added the 'openldap' user to the 'ssl-cert' group:

>sudo service slapd restart                    


Your server is now ready to accept the new TLS configuration.


Créez le fichier certinfo.ldif avec le contenu suivant (ajustez en conséquence, notre exemple suppose que nous avons créé les certificats en utilisant https://www.cacert.org) :

>vi /etc/ldap/certinfo.ldif                                     
                    
>dn: cn=config             
>add: olcTLSCACertificateFile              
>olcTLSCACertificateFile: /etc/ssl/certs/cacert.pem              
>-           
>add: olcTLSCertificateFile                 
>olcTLSCertificateFile: /etc/ssl/certs/ldap01_slapd_cert.pem           
>-         
>add: olcTLSCertificateKeyFile         
>olcTLSCertificateKeyFile: /etc/ssl/private/ldap01_slapd_key.pem              

Utilisez la commande ldapmodify pour informer slapd de notre emploi de TLS via la base de données slapd-config :

>sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f /etc/ldap/certinfo.ldif                            


test d'une connexion TLS:

> ldapsearch -x -b 'dc=lanathome,dc=com' -H 'ldap://localhost/' -D 'cn=admin,dc=lanathome,dc=com' -W -v -ZZ          

       
** make sure /etc/ldap/ldap.conf exists and contains TLS_CACERT      /etc/ssl/certs/cacert.pem **



## how to add a schema in openldap >2.4


ie. with sudo schema:


> cd /etc/ldap/slapd.d/cn\=config/           

> vi sudo.ldif       


>
dn: cn=sudo,cn=schema,cn=config
objectClass: olcSchemaConfig
cn: sudo
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.1 NAME 'sudoUser' DESC 'User(s) who may  run sudo' EQUALITY caseExactIA5Match SUBSTR caseExactIA5SubstringsMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.2 NAME 'sudoHost' DESC 'Host(s) who may run sudo' EQUALITY caseExactIA5Match SUBSTR caseExactIA5SubstringsMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.3 NAME 'sudoCommand' DESC 'Command(s) to be executed by sudo' EQUALITY caseExactIA5Match SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.4 NAME 'sudoRunAs' DESC 'User(s) impersonated by sudo (deprecated)' EQUALITY caseExactIA5Match SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.5 NAME 'sudoOption' DESC 'Options(s) followed by sudo' EQUALITY caseExactIA5Match SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.6 NAME 'sudoRunAsUser' DESC 'User(s) impersonated by sudo' EQUALITY caseExactIA5Match SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcAttributeTypes: ( 1.3.6.1.4.1.15953.9.1.7 NAME 'sudoRunAsGroup' DESC 'Group(s) impersonated by sudo' EQUALITY caseExactIA5Match SYNTAX 1.3.6.1.4.1.1466.115.121.1.26 )
olcObjectClasses: ( 1.3.6.1.4.1.15953.9.2.1 NAME 'sudoRole' SUP top STRUCTURAL DESC 'Sudoer Entries' MUST ( cn ) MAY ( sudoUser $ sudoHost $ sudoCommand $ sudoRunAs $ sudoRunAsUser $ sudoRunAsGroup $ sudoOption $ description ) )                        

> chown openldap:openldap sudo.ldif        