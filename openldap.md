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

first look at the installed schema 

>ldapsearch -LLLY EXTERNAL -H ldapi:/// -b cn=schema,cn=config dn           
>SASL/EXTERNAL authentication started             
>SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth              
>SASL SSF: 0            
>dn: cn=schema,cn=config          
>          
>dn: cn={0}core,cn=schema,cn=config            
>           
>dn: cn={1}cosine,cn=schema,cn=config         
>         
>dn: cn={2}nis,cn=schema,cn=config           
>           
>dn: cn={3}inetorgperson,cn=schema,cn=config           
>           
           

find/browse internet for /etc/ldap/schema/sudo.schema

>vi /etc/ldap/schema/sudo.schema            




>vi schema_convert.conf         
>include /etc/ldap/schema/sudo.schema            

>mkdir /tmp/ldif_output                            
>slaptest -f schema_convert.conf -F /tmp/ldif_output              

Edit the generated file
>vi /tmp/ldif_output/cn\=config/cn\=schema/cn\=\{0\}sudo.ldif             

changed the three head lines to this:
>dn: cn=sudo,cn=schema,cn=config       
>objectClass: olcSchemaConfig        
>cn: sudo         

Then delete these lines from the bottom of the file:
>structuralObjectClass:              
>entryUUID:              
>creatorsName:              
>createTimestamp:              
>entryCSN:              
>modifiersName:              
>modifyTimestamp:              


Insert the new schema to the ldap tree:

>ldapadd -Y EXTERNAL -H ldapi:/// -f /tmp/ldif_output/cn\=config/cn\=schema/cn\=\{0\}sudo.ldif             


Finally restart openldap

>service slapd restart           

ldapsearch should now returns the sudo schema:

>ldapsearch -LLLY EXTERNAL -H ldapi:/// -b cn=schema,cn=config dn
>SASL/EXTERNAL authentication started
>SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
>SASL SSF: 0
>dn: cn=schema,cn=config
>
>dn: cn={0}core,cn=schema,cn=config
>
>dn: cn={1}cosine,cn=schema,cn=config
>
>dn: cn={2}nis,cn=schema,cn=config
>
>dn: cn={3}inetorgperson,cn=schema,cn=config
>
>dn: cn={4}sudo,cn=schema,cn=config
