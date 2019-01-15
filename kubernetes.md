# kubernetes

[https://kubernetes.io/docs/setup/independent/install-kubeadm/](https://kubernetes.io/docs/setup/independent/install-kubeadm/)

## Installing docker

Docker
On each of your machines, install Docker. Version 18.06 is recommended, but 1.11, 1.12, 1.13 and 17.03 are known to work as well. Keep track of the latest verified Docker version in the Kubernetes release notes.

Use the following commands to install Docker on your system:

### Install Docker CE

Set up the repository

### Install required packages.
>    yum install yum-utils device-mapper-persistent-data lvm2

### Add docker repository.

>yum-config-manager \
>    --add-repo \
>    https://download.docker.com/linux/centos/docker-ce.repo

## Install docker ce.

>yum update && yum install docker-ce-18.06.1.ce

## Create /etc/docker directory.

>mkdir /etc/docker

***

# Setup daemon.

>
	cat > /etc/docker/daemon.json <<EOF
	{
	  "exec-opts": ["native.cgroupdriver=systemd"],
	  "log-driver": "json-file",
	  "log-opts": {
	    "max-size": "100m"
	  },
	  "storage-driver": "overlay2",
	  "storage-opts": [
	    "overlay2.override_kernel_check=true"
	  ]
	}
	EOF
>

***

>mkdir -p /etc/systemd/system/docker.service.d

Restart docker.

>systemctl daemon-reload
>systemctl restart docker


## Installing kubeadm

Setup
Picking the Right Solution
Downloading Kubernetes
Building from Source
v1.13 Release Notes
Bootstrapping Clusters with kubeadm
Installing kubeadm
Creating a single master cluster with kubeadm
Customizing control plane configuration with kubeadm
Options for Highly Available Topology
Creating Highly Available Clusters with kubeadm
Set up a High Availability etcd cluster with kubeadm
Configuring each kubelet in your cluster using kubeadm
Troubleshooting kubeadm
Turnkey Cloud Solutions
Running Kubernetes on AWS EC2
Running Kubernetes on Alibaba Cloud
Running Kubernetes on Azure
Running Kubernetes on CenturyLink Cloud
Running Kubernetes on Google Compute Engine
Running Kubernetes on Multiple Clouds with Stackpoint.io
Custom Cloud Solutions
CoreOS on AWS or GCE
Installing Kubernetes On-premises/Cloud Providers with Kubespray
Installing Kubernetes on AWS with kops
On-Premises VMs
Cloudstack
Kubernetes on DC/OS
oVirt
Kubernetes Version and Version Skew Support Policy
Building Large Clusters
Running in Multiple Zones
CRI installation
Creating a Custom Cluster from Scratch
Installing Kubernetes with Digital Rebar Provision (DRP) via KRIB
PKI Certificates and Requirements
Running Kubernetes Locally via Minikube
Validate Node Setup
Edit This Page
Installing kubeadm
This page shows how to install the kubeadm toolbox. For information how to create a cluster with kubeadm once you have performed this installation process, see the Using kubeadm to Create a Cluster page.

Check network adapters
If you have more than one network adapter, and your Kubernetes components are not reachable on the default route, we recommend you add IP route(s) so Kubernetes cluster addresses go via the appropriate adapter.

Check required ports

***

**Master node(s)**
Protocol	Direction	Port Range	Purpose	Used By
TCP	Inbound	6443*	Kubernetes API server	All
TCP	Inbound	2379-2380	etcd server client API	kube-apiserver, etcd
TCP	Inbound	10250	Kubelet API	Self, Control plane
TCP	Inbound	10251	kube-scheduler	Self
TCP	Inbound	10252	kube-controller-manager	Self

>firewall-cmd --add-port=6443/tcp --permanent

>firewall-cmd --add-port=2379/tcp --permanent

>firewall-cmd --add-port=2380/tcp --permanent

>firewall-cmd --add-port=10250/tcp --permanent

>firewall-cmd --add-port=10251/tcp --permanent

>firewall-cmd --add-port=10252/tcp --permanent

>firewall-cmd --reload


**Worker node(s)**
Protocol	Direction	Port Range	Purpose	Used By
TCP	Inbound	10250	Kubelet API	Self, Control plane
TCP	Inbound	30000-32767	NodePort Services**	All
** Default port range for NodePort Services.


>firewall-cmd --add-port=10250/tcp --permanent

>firewall-cmd --add-port=30000-32767/tcp --permanent

>firewall-cmd --reload


***

Any port numbers marked with * are overridable, so you will need to ensure any custom ports you provide are also open.

Although etcd ports are included in master nodes, you can also host your own etcd cluster externally or on custom ports.

The pod network plugin you use (see below) may also require certain ports to be open. Since this differs with each pod network plugin, please see the documentation for the plugins about what port(s) those need.


You will install these packages on all of your machines:

**kubeadm**: the command to bootstrap the cluster.

**kubelet**: the component that runs on all of the machines in your cluster and does things like starting pods and containers.

**kubectl**: the command line util to talk to your cluster.

kubeadm will not install or manage kubelet or kubectl for you, so you will need to ensure they match the version of the Kubernetes control panel you want kubeadm to install for you. If you do not, there is a risk of a version skew occurring that can lead to unexpected, buggy behaviour. However, one minor version skew between the kubelet and the control plane is supported, but the kubelet version may never exceed the API server version. For example, kubelets running 1.7.0 should be fully compatible with a 1.8.0 API server, but not vice versa.

Warning: These instructions exclude all Kubernetes packages from any system upgrades. This is because kubeadm and Kubernetes require special attention to upgrade.

>
	cat <<EOF > /etc/yum.repos.d/kubernetes.repo
	[kubernetes]
	name=Kubernetes
	baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
	enabled=1
	gpgcheck=1
	repo_gpgcheck=1
	gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-
	package-key.gpg
	exclude=kube*
	EOF
>

Set SELinux in permissive mode (effectively disabling it)

>
	setenforce 0
        sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
        yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
        systemctl enable kubelet && systemctl start kubelet
>


Note:

Setting SELinux in permissive mode by running setenforce 0 and sed ... effectively disables it. This is required to allow containers to access the host filesystem, which is needed by pod networks for example. You have to do this until SELinux support is improved in the kubelet.
Some users on RHEL/CentOS 7 have reported issues with traffic being routed incorrectly due to iptables being bypassed. You should ensure net.bridge.bridge-nf-call-iptables is set to 1 in your sysctl config, e.g.

>
	cat <<EOF >  /etc/sysctl.d/k8s.conf
	net.bridge.bridge-nf-call-ip6tables = 1
	net.bridge.bridge-nf-call-iptables = 1
	EOF

	sysctl --system
>


## Troubleshooting
If you are running into difficulties with kubeadm, please consult our [troubleshooting docs](https://kubernetes.io/docs/setup/independent/troubleshooting-kubeadm/).

### commands

>
	kubectl get nodes --all-namespaces
	NAME         STATUS     ROLES    AGE   VERSION
	kubernetes   NotReady   master   31m   v1.13.2
>

>
	$ kubectl get pods --all-namespaces
	NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
	kube-system   coredns-86c58d9df4-7kpxg             0/1     Pending   0          31m
	kube-system   coredns-86c58d9df4-btf7q             0/1     Pending   0          31m
	kube-system   etcd-kubernetes                      1/1     Running   0          31m
	kube-system   kube-apiserver-kubernetes            1/1     Running   0          31m
	kube-system   kube-controller-manager-kubernetes   1/1     Running   0          31m
	kube-system   kube-proxy-p4tv4                     1/1     Running   0          31m
	kube-system   kube-scheduler-kubernetes            1/1     Running   0          31m
>

>
	$ kubectl get nodes --all-namespaces
	NAME         STATUS     ROLES    AGE   VERSION
	kubernetes   NotReady   master   31m   v1.13.2
>

>
	$ kubectl apply -n kube-system -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
	serviceaccount/weave-net created
	clusterrole.rbac.authorization.k8s.io/weave-net created
	clusterrolebinding.rbac.authorization.k8s.io/weave-net created
	role.rbac.authorization.k8s.io/weave-net created
	rolebinding.rbac.authorization.k8s.io/weave-net created
	daemonset.extensions/weave-net created
>

>
	$ kubectl get pods --all-namespaces
	NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
	kube-system   coredns-86c58d9df4-7kpxg             1/1     Running   0          38m
	kube-system   coredns-86c58d9df4-btf7q             1/1     Running   0          38m
	kube-system   etcd-kubernetes                      1/1     Running   0          37m
	kube-system   kube-apiserver-kubernetes            1/1     Running   0          37m
	kube-system   kube-controller-manager-kubernetes   1/1     Running   1          37m
	kube-system   kube-proxy-p4tv4                     1/1     Running   0          38m
	kube-system   kube-scheduler-kubernetes            1/1     Running   1          37m
	kube-system   weave-net-p5zsl                      2/2     Running   0          2m36s
>

>
	$ kubectl get nodes
	NAME         STATUS   ROLES    AGE   VERSION
	kubernetes   Ready    master   40m   v1.13.2
>

List bootstrap tokens on the server.

>
        $ kubeadm token list
        TOKEN                     TTL       EXPIRES                     USAGES                   DESCRIPTION                                                
        EXTRA GROUPS
        tpioi8.485mxny5dd3s8ct4   1h        2019-01-15T21:31:42+01:00   authentication,signing   The default 
        bootstrap token generated by 'kubeadm init'.   system:bootstrappers:kubeadm:default-node-token
>

Joining your nodes
The nodes are where your workloads (containers and pods, etc) run. To add new nodes to your cluster do the following for each machine:

1. SSH to the machine
2. Become root (e.g. sudo su -)
3. Run the command that was output by kubeadm init. For example:

>
        kubeadm join --token <token> <master-ip>:<master-port> --discovery-token-ca-cert-hash sha256:<hash>
>
If you do not have the token, you can get it by running the following command on the master node:

>
kubeadm token list
>

The output is similar to this:

>
        TOKEN                    TTL  EXPIRES              USAGES           DESCRIPTION            EXTRA GROUPS
        8ewj1p.9r9hcjoqgajrj4gi  23h  2018-06-12T02:51:28Z authentication,  The default bootstrap  system:
                                                   signing          token generated by     bootstrappers:
                                                                    'kubeadm init'.        kubeadm:
                                                                                           default-node-token
>

By default, tokens expire after 24 hours. If you are joining a node to the cluster after the current token has expired, you can create a new token by running the following command on the master node:

>
        kubeadm token create
>

The output is similar to this:

5didvk.d09sbcov8ph2amjw

If you don’t have the value of --discovery-token-ca-cert-hash, you can get it by running the following command chain on the master node:

>
        openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | \
           openssl dgst -sha256 -hex | sed 's/^.* //'
>

The output is similar to this:

8cb2de97839780a412b93877f8507ad6c94f73add17d5d7058e91741c9d5ec78

Pods stuck at terminating status

        $ kubectl get pods --all-namespaces
        NAMESPACE     NAME                                 READY   STATUS              RESTARTS   AGE
        kube-system   coredns-86c58d9df4-nmxcx             0/1     ContainerCreating   0          47m
        kube-system   coredns-86c58d9df4-q8wxh             0/1     Terminating         0          22h
>

then delete terminating pods with:

>
        $ kubectl delete pod --grace-period=0 --force --namespace kube-system coredns-86c58d9df4-q8wxh
        warning: Immediate deletion does not wait for confirmation that the running resource has been terminated.                                 
        The resource may continue to run on the cluster indefinitely.
        pod "coredns-86c58d9df4-q8wxh" force deleted
>