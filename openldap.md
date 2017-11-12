# openldap

Installez les paquets gnutls-bin et ssl-cert :

>sudo apt install gnutls-bin ssl-cert     

Créer une clé privée pour l'autorité de certification :

>sudo sh -c "certtool --generate-privkey > /etc/ldap/sasl2/private/cakey.pem"         

Créez le modèle ou le fichier /etc/ldap/sasl2/ca.info pour définir le CA :

>cn = lanathome     
>ca       
>cert_signing_key       


Créer le certificat d'autorité de certification auto-signé :

>sudo certtool --generate-self-signed --load-privkey /etc/ldap/sasl2/private/cakey.pem --template /etc/ldap/sasl2/ca.info --outfile /etc/ldap/sasl2/certs/cacert.pem    
    
Créer une clef privée pour le serveur :

>sudo certtool --generate-privkey --bits 1024 --outfile /etc/ldap/sasl2/private/openldap.lanathome.com_slapd_key.pem       

Replace ldap01 in the filename with your server's hostname. Naming the certificate and key for the host and service that will be using them will help keep things clear.

Créez le fichier d'informations /etc/ldap/sasl2/openldap.lanathome.com.info contenant :

>organization = LANATHOME     
>cn = openldap.lanathome.com         
>tls_www_server        
>encryption_key          
>signing_key        
>expiration_days = 3650           

Le certificat ci-dessus est valable pendant 10 ans. Ajustez en conséquence.

Créer le certificat du serveur :

>sudo certtool --generate-certificate --load-privkey /etc/ldap/sasl2/private/openldap.lanathome.com_slapd_key.pem --load-ca-certificate /etc/ldap/sasl2/certs/cacert.pem --load-ca-privkey /etc/ldap/sasl2/private/cakey.pem --template /etc/ldap/sasl2/openldap.lanathome.com.info --outfile /etc/ldap/sasl2/certs/openldap.lanathome.com_slapd_cert.pem                 

Adjust permissions and ownership:

>sudo chgrp openldap /etc/ldap/sasl2/private/openldap.lanathome.com_slapd_key.pem             
>sudo chmod 0640 /etc/ldap/sasl2/private/openldap.lanathome.com_slapd_key.pem                      
>sudo gpasswd -a openldap ssl-cert          

Now restart slapd, since we added the 'openldap' user to the 'ssl-cert' group:

>sudo systemctl restart slapd.service     

Your server is now ready to accept the new TLS configuration.

Créez le fichier certinfo.ldif avec le contenu suivant (ajustez en conséquence, notre exemple suppose que nous avons créé les certificats en utilisant https://www.cacert.org) :

>dn: cn=config          
>add: olcTLSCACertificateFile          
>olcTLSCACertificateFile: /etc/ldap/sasl2/certs/cacert.pem                 
>-            
>add: olcTLSCertificateFile                      
>olcTLSCertificateFile: /etc/ldap/sasl2/certs/openldap.lanathome.com_slapd_cert.pem                
>-              
>add: olcTLSCertificateKeyFile                
>olcTLSCertificateKeyFile: /etc/ldap/sasl2/private/openldap.lanathome.com_slapd_key.pem               
    

Utilisez la commande ldapmodify pour informer slapd de notre emploi de TLS via la base de données slapd-config :

>sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f /etc/ldap/sasl2/certinfo.ldif               

Contrairement à la croyance populaire, vous n'avez pas besoin de ldaps :// dans /etc/default/slapd pour utiliser le chiffrement. Vous devriez avoir seulement :

SLAPD_SERVICES="ldap:/// ldapi:///"
LDAP over TLS/SSL (ldaps://) is deprecated in favour of StartTLS. The latter refers to an existing LDAP session (listening on TCP port 389) becoming protected by TLS/SSL whereas LDAPS, like HTTPS, is a distinct encrypted-from-the-start protocol that operates over TCP port 636.

