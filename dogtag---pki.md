The Dogtag Certificate System is an enterprise-class open source Certificate Authority (CA). It is a full-featured system, and has been hardened by real-world deployments. It supports all aspects of certificate lifecycle management, including key archival, OCSP and smartcard management, and much more. The Dogtag Certificate System can be downloaded for free and set up in less than an hour.

my implementation: [https://dogtag.lanathome.com:8443/ca/ee/ca/](https://dogtag.lanathome.com:8443/ca/ee/ca/)

### retrieve root ca certificate


![CA Certificate Chain](https://github.com/agrosshans/master/blob/master/dogtag1.png)


copy the certificate


***

`
-----BEGIN CERTIFICATE-----
XXXXxxXXXxxxXxXXXxXXXXXXXxxxxxxX9x0XXXxXXXXXXXXxXXXXXXXXXX1xXX5x
xXxxxXXxX29xXXXxXXXXXXXXXXxxx2xxxX9xX2X0XX8xXXXXXXXXXXXXXXXXxXxx
xX5xXXXxxxXxXxxxXXXxXX4XXXX4XXXxXXX5XxXxXXxXXXX4XXXxXXX4XxXxXXxx
XxXXXXXXX1XXXxxXxXXxXXXxx21xXxXxxXXXXXXXX1XXXxxXxXxxXXXxxXXxxXXx
XX0XX1XXXxxXX0XxX2xxxxxxXxXXXXX0xXXxX2X0XXXXXXXxXXXXXxXXxxxXXXXX
XXXXxxXXXXXXXXxXxxXXXXxXxX+20XxXXx/2xxxx6x3xxXXxxXxXXxXXX17Xx9XX
3XXXxXxX/xxxXX58x2x+XxxxxxxxXxXXXx2xX8xXxx4X/xxx+xxx0xx7xxxXXXX3
XXXXXxxX+xX0XxXxXxXXx42x8xxxxxXx8XX4xXXXXxxXxXXxXXxXxxxXXxxXxXxX
xxXxxXx40Xxx1X+xXX2xX8xXXX7Xxx3xx1xXxX1XX2xxX0XxXXXxXX8xXxxxxxx8
x/XXXxxxXXxXx4xxXXxx27XXX9XxXXxxxX05xxxx9xxxX/xXxXXxXxxXxxx44xxX
xxXX1XxXxXxXxxXXx2xX1x+XXXx8xxxX/XX13Xxx2XXXXxXXXxXXxxXXxxXxXxXX
XXXXXXXXxXXX7x1xX8xXXXXXX3x89XXXxxX1xXXXXxXXXXXXXx8XXXXXXXX/XX4X
X1XxXxXX/xXXXxXXxxXxXxXXXX4XXxXXXx3xXXXXxXXXxX93xXXx062xXxxxXXXX
XxXXXXXXXXXXXXX2XXXXXXxXXXXXXxXXxxxxxXXxXx8xXX9xxXXxXxxxxxX0xX9x
XX5xx206XXX4XX9xXX9xX3XxXX0XXXxXXXx3XXXXXxXXX4XXXXXx5X7/4Xx1Xxx/
xXX9XxXXXX5+XXXXxXxXXX3xXxxXxXxxxx2XxX6XxX4X/XxxXXxX4Xx7XXxxxXXx
XxXX7XxXxxX7xXx+X7XxXxXXXxxX3XXxXXXX/XXx2xXxxxxXXXXXxXxXXxxXXXx4
XXXxxXXXXXX+7Xx4XX4XX5xXX8xxXXXXXXX/xxx2xX4xxX4XXX3xx4xXxX+XXx41
xXXXxXXxxX/X+XXxXxx4x30xX+xXxX4XXX1XXx+XXXXxXX56xxxxXxxXXxXXXXX7
xXXxXX2/x3xXXX2XxxXXxx7Xx8Xx1xXxXXxXX/XXxXxxxx0/xX2x8XX1XxXXXXXx
3x+1XxXx
-----END CERTIFICATE-----
`

***


and place it to the remote host.

from the remote host:

    # cd /etc/pki/ca-trust/source/anchors/ ; vi ca-trust-lanathome.com.crt             

and run:

    # update-ca-trust extract      



# renew expired certificate


[Renewing-System-Certificates](https://github.com/dogtagpki/pki/wiki/Renewing-System-Certificates)

    # [root@dogtag crt]# pki-server cert-find
          Cert ID: ca_signing
      Nickname: ca_signing
      Token: Internal Key Storage Token
      Serial Number: 0x1
      Subject DN: CN=CA Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Issuer DN: CN=CA Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Not Valid Before: Sun Oct 28 20:24:24 2018
      Not Valid After: Thu Oct 28 20:24:24 2038

      Cert ID: ca_ocsp_signing
      Nickname: ca_ocsp_signing
      Token: Internal Key Storage Token
      Serial Number: 0xe
      Subject DN: CN=CA OCSP Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Issuer DN: CN=CA Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Not Valid Before: Sat Oct 10 10:13:11 2020
      Not Valid After: Fri Sep 30 10:13:11 2022

      Cert ID: sslserver
      Nickname: sslserver
      Token: Internal Key Storage Token
      Serial Number: 0xf
      Subject DN: CN=dogtag.lanathome.com,OU=pki-tomcat,O=lanathome.com
      Issuer DN: CN=CA Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Not Valid Before: Sat Oct 10 10:54:34 2020
      Not Valid After: Fri Sep 30 10:54:34 2022

      Cert ID: subsystem
      Nickname: subsystem
      Token: Internal Key Storage Token
      Serial Number: 0x10
      Subject DN: CN=Subsystem Certificate,OU=pki-tomcat,O=lanathome.com
      Issuer DN: CN=CA Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Not Valid Before: Sat Oct 10 10:56:51 2020
      Not Valid After: Fri Sep 30 10:56:51 2022

      Cert ID: ca_audit_signing
      Nickname: ca_audit_signing
      Token: Internal Key Storage Token
      Serial Number: 0x5
      Subject DN: CN=CA Audit Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Issuer DN: CN=CA Signing Certificate,OU=pki-tomcat,O=lanathome.com
      Not Valid Before: Sun Oct 28 20:24:24 2018
      Not Valid After: Sat Oct 17 20:24:24 2020


from the WEBUI: go to "Renewal: Renew certificate to be manually approved by agents" and renew the certificate.
use Serial Number of Certificate to Renew (ie. 0x5 for Cert ID: ca_audit_signing)

from the CLI: approve the request
    pki -d ~/.dogtag/pki-tomcat/ca/alias -c xxxxxxx -n caadmin \
        ca-cert-request-review 29 --action approve

from the WEBUI: retrieve the certificate from its Request identifier (ie. 29)
copy the certificate content to a file (ie. ca_audit_signing.crt)

`
-----BEGIN CERTIFICATE-----
XXXXxxXXXxxxXxXXXxXXXXXXXxxxxxxX9x0XXXxXXXXXXXXxXXXXXXXXXX1xXX5x
xXxxxXXxX29xXXXxXXXXXXXXXXxxx2xxxX9xX2X0XX8xXXXXXXXXXXXXXXXXxXxx
xX5xXXXxxxXxXxxxXXXxXX4XXXX4XXXxXXX5XxXxXXxXXXX4XXXxXXX4XxXxXXxx
XxXXXXXXX1XXXxxXxXXxXXXxx21xXxXxxXXXXXXXX1XXXxxXxXxxXXXxxXXxxXXx
XX0XX1XXXxxXX0XxX2xxxxxxXxXXXXX0xXXxX2X0XXXXXXXxXXXXXxXXxxxXXXXX
XXXXxxXXXXXXXXxXxxXXXXxXxX+20XxXXx/2xxxx6x3xxXXxxXxXXxXXX17Xx9XX
3XXXxXxX/xxxXX58x2x+XxxxxxxxXxXXXx2xX8xXxx4X/xxx+xxx0xx7xxxXXXX3
XXXXXxxX+xX0XxXxXxXXx42x8xxxxxXx8XX4xXXXXxxXxXXxXXxXxxxXXxxXxXxX
xxXxxXx40Xxx1X+xXX2xX8xXXX7Xxx3xx1xXxX1XX2xxX0XxXXXxXX8xXxxxxxx8
x/XXXxxxXXxXx4xxXXxx27XXX9XxXXxxxX05xxxx9xxxX/xXxXXxXxxXxxx44xxX
xxXX1XxXxXxXxxXXx2xX1x+XXXx8xxxX/XX13Xxx2XXXXxXXXxXXxxXXxxXxXxXX
XXXXXXXXxXXX7x1xX8xXXXXXX3x89XXXxxX1xXXXXxXXXXXXXx8XXXXXXXX/XX4X
X1XxXxXX/xXXXxXXxxXxXxXXXX4XXxXXXx3xXXXXxXXXxX93xXXx062xXxxxXXXX
XxXXXXXXXXXXXXX2XXXXXXxXXXXXXxXXxxxxxXXxXx8xXX9xxXXxXxxxxxX0xX9x
XX5xx206XXX4XX9xXX9xX3XxXX0XXXxXXXx3XXXXXxXXX4XXXXXx5X7/4Xx1Xxx/
xXX9XxXXXX5+XXXXxXxXXX3xXxxXxXxxxx2XxX6XxX4X/XxxXXxX4Xx7XXxxxXXx
XxXX7XxXxxX7xXx+X7XxXxXXXxxX3XXxXXXX/XXx2xXxxxxXXXXXxXxXXxxXXXx4
XXXxxXXXXXX+7Xx4XX4XX5xXX8xxXXXXXXX/xxx2xX4xxX4XXX3xx4xXxX+XXx41
xXXXxXXxxX/X+XXxXxx4x30xX+xXxX4XXX1XXx+XXXXxXX56xxxxXxxXXxXXXXX7
xXXxXX2/x3xXXX2XxxXXxx7Xx8Xx1xXxXXxXX/XXxXxxxx0/xX2x8XX1XxXXXXXx
3x+1XxXx
-----END CERTIFICATE-----
`

then, shutdown the server:

    $ systemctl stop pki-tomcatd@pki-tomcat.service

them, update the NSS database and CS.cfg with the following commands:

    $ pki-server subsystem-cert-update ca ocsp_signing --cert /home/ngr/crt/ca_ocsp_signing.crt
    $ pki-server subsystem-cert-update ca sslserver --cert /home/ngr/crt/sslserver.crt
    $ pki-server subsystem-cert-update ca subsystem --cert /home/ngr/crt/subsystem.crt
    $ pki-server subsystem-cert-update ca audit_signing --cert /home/ngr/crt/ca_audit_signing.crt

and finally, restart the server:

    $ systemctl start pki-tomcatd@pki-tomcat.service

rerun the pki-server cert-find to confirm all internal certificate have been renewed. check the "Not Valid After value".