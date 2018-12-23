# Docker




### common issues

Error response from daemon: Get https://help/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)

>sudo vi /etc/resolv.conf        

then add:

nameserver 8.8.8.8

and finally try to login:

>$ docker login        
>Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to >https://hub.docker.com to create one.
>Username: agrosshans
>Password: 
>WARNING! Your password will be stored unencrypted in /home/ngr/.docker/config.json.
>Configure a credential helper to remove this warning. See
>https://docs.docker.com/engine/reference/commandline/login/#credentials-store
>
>Login Succeeded
