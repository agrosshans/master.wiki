# samba

## list samba share


>\# smbclient -L //192.168.1.254/share -U ngr      

## mount a samba share from freebox



>\# mount.cifs //192.168.1.254/Disque\ dur /mnt/smb/ -o user=ngr,uid=10001,gid=5001,rw              