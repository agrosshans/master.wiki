# kubernetes

[https://kubernetes.io/docs/setup/independent/install-kubeadm/](https://kubernetes.io/docs/setup/independent/install-kubeadm/)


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

Before you begin
Verify the MAC address and product_uuid are unique for every node
Check network adapters
Check required ports
Installing runtime
Installing kubeadm, kubelet and kubectl
Configure cgroup driver used by kubelet on Master Node
Troubleshooting
What's next
Before you begin
One or more machines running one of:
Ubuntu 16.04+
Debian 9
CentOS 7
RHEL 7
Fedora 25/26 (best-effort)
HypriotOS v1.0.1+
Container Linux (tested with 1800.6.0)
2 GB or more of RAM per machine (any less will leave little room for your apps)
2 CPUs or more
Full network connectivity between all machines in the cluster (public or private network is fine)
Unique hostname, MAC address, and product_uuid for every node. See here for more details.
Certain ports are open on your machines. See here for more details.
Swap disabled. You MUST disable swap in order for the kubelet to work properly.
Verify the MAC address and product_uuid are unique for every node
You can get the MAC address of the network interfaces using the command ip link or ifconfig -a
The product_uuid can be checked by using the command sudo cat /sys/class/dmi/id/product_uuid
It is very likely that hardware devices will have unique addresses, although some virtual machines may have identical values. Kubernetes uses these values to uniquely identify the nodes in the cluster. If these values are not unique to each node, the installation process may fail.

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


**Worker node(s)**
Protocol	Direction	Port Range	Purpose	Used By
TCP	Inbound	10250	Kubelet API	Self, Control plane
TCP	Inbound	30000-32767	NodePort Services**	All
** Default port range for NodePort Services.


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

`
$ cat <<EOF > /etc/yum.repos.d/kubernetes.repo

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
`

> # Set SELinux in permissive mode (effectively disabling it)
>setenforce 0

>sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config


>yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes


>systemctl enable kubelet && systemctl start kubelet



Note:

Setting SELinux in permissive mode by running setenforce 0 and sed ... effectively disables it. This is required to allow containers to access the host filesystem, which is needed by pod networks for example. You have to do this until SELinux support is improved in the kubelet.
Some users on RHEL/CentOS 7 have reported issues with traffic being routed incorrectly due to iptables being bypassed. You should ensure net.bridge.bridge-nf-call-iptables is set to 1 in your sysctl config, e.g.

>cat <<EOF >  /etc/sysctl.d/k8s.conf
>net.bridge.bridge-nf-call-ip6tables = 1
>net.bridge.bridge-nf-call-iptables = 1
>EOF
>sysctl --system


## Troubleshooting
If you are running into difficulties with kubeadm, please consult our [troubleshooting docs](https://kubernetes.io/docs/setup/independent/troubleshooting-kubeadm/).

### commands

>$ kubectl get nodes --all-namespaces
>NAME         STATUS     ROLES    AGE   VERSION
>kubernetes   NotReady   master   31m   v1.13.2

>$ kubectl get pods --all-namespaces
NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
kube-system   coredns-86c58d9df4-7kpxg             0/1     Pending   0          31m
kube-system   coredns-86c58d9df4-btf7q             0/1     Pending   0          31m
kube-system   etcd-kubernetes                      1/1     Running   0          31m
kube-system   kube-apiserver-kubernetes            1/1     Running   0          31m
kube-system   kube-controller-manager-kubernetes   1/1     Running   0          31m
kube-system   kube-proxy-p4tv4                     1/1     Running   0          31m
kube-system   kube-scheduler-kubernetes            1/1     Running   0          31m

>$ kubectl get nodes --all-namespaces
>NAME         STATUS     ROLES    AGE   VERSION
>kubernetes   NotReady   master   31m   v1.13.2

>$ kubectl apply -n kube-system -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
>serviceaccount/weave-net created
>clusterrole.rbac.authorization.k8s.io/weave-net created
>clusterrolebinding.rbac.authorization.k8s.io/weave-net created
>role.rbac.authorization.k8s.io/weave-net created
>rolebinding.rbac.authorization.k8s.io/weave-net created
>daemonset.extensions/weave-net created

>$ kubectl get pods --all-namespaces
>NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
>kube-system   coredns-86c58d9df4-7kpxg             1/1     Running   0          38m
>kube-system   coredns-86c58d9df4-btf7q             1/1     Running   0          38m
>kube-system   etcd-kubernetes                      1/1     Running   0          37m
>kube-system   kube-apiserver-kubernetes            1/1     Running   0          37m
>kube-system   kube-controller-manager-kubernetes   1/1     Running   1          37m
>kube-system   kube-proxy-p4tv4                     1/1     Running   0          38m
>kube-system   kube-scheduler-kubernetes            1/1     Running   1          37m
>kube-system   weave-net-p5zsl                      2/2     Running   0          2m36s

>$ kubectl get nodes
>NAME         STATUS   ROLES    AGE   VERSION
>kubernetes   Ready    master   40m   v1.13.2

