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