# Mac OS X

### Reset the DNS cache in OS X

[https://support.apple.com/en-us/HT202516](https://support.apple.com/en-us/HT202516)

OS X Yosemite and later
Use the following Terminal command to reset the DNS cache in OS X v10.10.4 or later:

>sudo killall -HUP mDNSResponder                   

Use the following Terminal command to reset the DNS cache in OS X v10.10 through v10.10.3:

>sudo discoveryutil mdnsflushcache            