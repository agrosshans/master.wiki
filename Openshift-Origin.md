# Openshift Origin

### environment


### install

### issue and resolution

troubleshooting guide:

[openshift troubleshooting guide](http://v1.uncontained.io/playbooks/troubleshooting/troubleshooting_guide.html)

> error: build error: Failed to push image: API error (404): {"message":"open /etc/docker/certs.d/docker-registry.default.svc:5000/node-client-ca.crt: no such file or directory"}              

Solution:

copy the cert from master to every single Openshift nodes:

> cp /etc/origin/master/client-ca-bundle.crt /etc/origin/node/client-ca.crt           