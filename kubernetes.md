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


Setup a kubernetes cluster:

>
	swapoff -a
>

>
	kubeadm reset
>

>
	systemctl restart kubelet
>

>
	kubeadm init --ignore-preflight-errors=all
>

run the following as a regular user:

>
        $ mkdir -p $HOME/.kube
        $ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
        $ sudo chown $(id -u):$(id -g) $HOME/.kube/config   
>

>
	$ kubectl apply -n kube-system -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | 
        base64 | tr -d '\n')"
	serviceaccount/weave-net created
	clusterrole.rbac.authorization.k8s.io/weave-net created
	clusterrolebinding.rbac.authorization.k8s.io/weave-net created
	role.rbac.authorization.k8s.io/weave-net created
	rolebinding.rbac.authorization.k8s.io/weave-net created
	daemonset.extensions/weave-net created
>

>
	$ kubectl get nodes --all-namespaces
          NAME         STATUS   ROLES    AGE    VERSION
          kubernetes   Ready    master   3m3s   v1.13.2
>

>
	$ kubectl get pods --all-namespaces
NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
kube-system   coredns-86c58d9df4-58tl5             1/1     Running   0          2m44s
kube-system   coredns-86c58d9df4-p2n2q             1/1     Running   0          2m44s
kube-system   etcd-kubernetes                      1/1     Running   0          114s
kube-system   kube-apiserver-kubernetes            1/1     Running   0          99s
kube-system   kube-controller-manager-kubernetes   1/1     Running   0          108s
kube-system   kube-proxy-7btwz                     1/1     Running   0          2m44s
kube-system   kube-scheduler-kubernetes            1/1     Running   0          108s
kube-system   weave-net-rww8s                      2/2     Running   0          13s


>
	$ kubectl get nodes --all-namespaces
	NAME         STATUS     ROLES    AGE   VERSION
	kubernetes   NotReady   master   31m   v1.13.2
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

join nodes to the cluster


as root on a node:

>
	# rm /etc/kubernetes/kubelet.conf /etc/kubernetes/bootstrap-kubelet.conf /etc/kubernetes/pki/ca.crt
	rm: remove regular file ‘/etc/kubernetes/kubelet.conf’? y
	rm: remove regular file ‘/etc/kubernetes/bootstrap-kubelet.conf’? y
	rm: remove regular file ‘/etc/kubernetes/pki/ca.crt’? y
>

disable swap:

>
	# swapoff -a
>

run kubeadm join:
>
	# kubeadm join 192.168.1.82:6443 --token cprtsb.rsmqkc7ztld45g07 --discovery-token-ca-cert-hash sha256:7f4ab9aacce53ae3ef9211898771feae69f9b079ac18ab44e7e56081258b997c --ignore-preflight-errors=all
	[preflight] Running pre-flight checks
	[discovery] Trying to connect to API Server "192.168.1.82:6443"
	[discovery] Created cluster-info discovery client, requesting info from "https://192.168.1.82:6443"
	[discovery] Requesting info from "https://192.168.1.82:6443" again to validate TLS against the pinned public key
	[discovery] Cluster info signature and contents are valid and TLS certificate validates against pinned roots, will use API Server "192.168.1.82:6443"
	[discovery] Successfully established connection with API Server "192.168.1.82:6443"
	[join] Reading configuration from the cluster...
	[join] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -oyaml'
	[kubelet] Downloading configuration for the kubelet from the "kubelet-config-1.13" ConfigMap in the kube-system namespace
	[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
	[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
	[kubelet-start] Activating the kubelet service
	[tlsbootstrap] Waiting for the kubelet to perform the TLS Bootstrap...
	[patchnode] Uploading the CRI Socket information "/var/run/dockershim.sock" to the Node API object "docker05" as an annotation

	This node has joined the cluster:
	* Certificate signing request was sent to apiserver and a response was received.
	* The Kubelet was informed of the new secure connection details.

	Run 'kubectl get nodes' on the master to see this node join the cluster.
>

from the master check the node availability

>
       	$ kubectl get nodes --all-namespaces
	NAME         STATUS   ROLES    AGE     VERSION
	docker05     **Ready**    <none>   2m14s   v1.13.2
	docker06     **Ready**    <none>   97s     v1.13.2
	kubernetes   **Ready**    master   9m21s   v1.13.2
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


## Troubleshooting
If you are running into difficulties with kubeadm, please consult our [troubleshooting docs](https://kubernetes.io/docs/setup/independent/troubleshooting-kubeadm/).


deploy a pod:

>
        kubectl apply -f training/k8s/pod.yml 
>

>
      $ kubectl describe pods hello-pod
            Name:               hello-pod
            Namespace:          default
            Priority:           0
            PriorityClassName:  <none>
            Node:               docker05/192.168.1.79
            Start Time:         Wed, 16 Jan 2019 22:28:24 +0100
            Labels:             version=v1
                                zone=prod
            Annotations:        kubectl.kubernetes.io/last-applied-configuration:
                                  {"apiVersion":"v1","kind":"Pod","metadata":{"annotations":{},"labels": 
            {"version":"v1","zone":"prod"},"name":"hello-pod","namespace":"defau...
            Status:             Pending
            IP:                 
            Containers:
              hello-ctr:
                Container ID:   
                Image:          nigelpoulton/k8sbook:latest
                Image ID:       
                Port:           8080/TCP
                Host Port:      0/TCP
                State:          Waiting
                  Reason:       ContainerCreating
                Ready:          False
                Restart Count:  0
                Environment:    <none>
                Mounts:
                  /var/run/secrets/kubernetes.io/serviceaccount from default-token-7j4f8 (ro)
            Conditions:
              Type              Status
              Initialized       True 
              Ready             False 
              ContainersReady   False 
              PodScheduled      True 
            Volumes:
              default-token-7j4f8:
                Type:        Secret (a volume populated by a Secret)
                SecretName:  default-token-7j4f8
                Optional:    false
            QoS Class:       BestEffort
            Node-Selectors:  <none>
            Tolerations:     node.kubernetes.io/not-ready:NoExecute for 300s
                             node.kubernetes.io/unreachable:NoExecute for 300s
            Events:
              Type    Reason     Age    From               Message
              ----    ------     ----   ----               -------
              Normal  Scheduled  2m33s  default-scheduler  Successfully assigned default/hello-pod to docker05
>

get events:

>
        kubectl get events --all-namespaces
>

Remove deleted k8s nodes from Weave Net:

>
        kubectl exec -n kube-system weave-net-wpmr2 -c weave -- /home/weave/weave --local status ipam
        5e:16:b3:4e:7b:4e(kubernetes)          1048576 IPs (100.0% of total) (4 active)
>



### upgrade Kubernetes

Check if the packages are version-locked:

>
        $ sudo dnf versionlock list
        Last metadata expiration check: 0:07:13 ago on Tue 22 Dec 2026 04:38:58 PM CET.
        kubeadm-0:1.32.4-150500.1.1.*
        kubectl-0:1.32.4-150500.1.1.*
        kubelet-0:1.32.4-150500.1.1.*
>

If kubeadm, kubelet, and kubectl appear in that list, clear the locks:
>
        sudo dnf versionlock delete 'kubeadm*' 'kubelet*' 'kubectl*'
>

Configure the v1.35 Repository on CentOS 9

>
        sudo tee /etc/yum.repos.d/kubernetes.repo << 'EOF'
        [kubernetes]
        name=Kubernetes
        baseurl=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/
        enabled=1
        gpgcheck=1
        gpgkey=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/repodata/repomd.xml.key
        EOF
>

>
        sudo dnf clean all
        sudo dnf makecache
>

Verify v1.35 Packages are Available

>
        sudo dnf list --showduplicates kubeadm --disableexcludes=kubernetes
        Last metadata expiration check: 0:01:18 ago on Tue 22 Dec 2026 04:15:32 PM CET.
        Installed Packages
        kubeadm.x86_64                                                             1.34.13-150500.1.3                                                                            
        @@commandline
        Available Packages
        kubeadm.aarch64                                                            1.35.0-150500.1.1                                                                     
        kubernetes   
        kubeadm.ppc64le                                                            1.35.0-150500.1.1                                                                     
        kubernetes   
        kubeadm.s390x                                                              1.35.0-150500.1.1                                                                     
        kubernetes   
        kubeadm.src                                                                1.35.0-150500.1.1                                                             
        kubernetes   
        kubeadm.x86_64                                                             1.35.0-150500.1.1                                                             
        kubernetes  
>

>
        kubectl drain kubernetes-control-plane.local.lanathome.org --ignore-daemonsets --delete-emptydir-data
        sudo dnf install -y 'kubeadm-1.35.*' --disableexcludes=all
        sudo kubeadm upgrade plan
        sudo kubeadm upgrade apply v1.35.0
>

>
        sudo systemctl daemon-reload
        sudo systemctl restart kubelet
        kubectl uncordon kubernetes-control-plane.local.lanathome.org
>

Install kubeadm and Run the v1.35 Upgrade

>
        sudo dnf install -y 'kubeadm-1.35.*' --disableexcludes=all
        sudo kubeadm upgrade plan
        sudo kubeadm upgrade apply v1.35.0
>

>
        kubectl drain kubernetes-control-plane.local.lanathome.org --ignore-daemonsets --delete-emptydir-data
        sudo dnf install -y 'kubelet-1.35.*' 'kubectl-1.35.*' --disableexcludes=all
        sudo systemctl daemon-reload
        sudo systemctl restart kubelet
>

Verify the Control Plane was upgraded:
>
        $ kubectl get nodes
        NAME                                           STATUS                     ROLES           AGE    VERSION
        kubernetes-control-plane.local.lanathome.org   Ready,SchedulingDisabled   control-plane   613d   v1.34.13
        kubernetes-worker-node1.local.lanathome.org    Ready                      <none>          613d   v1.33.13
        kubernetes-worker-node2.local.lanathome.org    Ready                      <none>          613d   v1.33.13
>

unDrain the Control Plane:
>
        kubectl uncordon kubernetes-control-plane.local.lanathome.org
>

Verify the Control Plane was upgraded and the Control Plane was undrained

>
        $ kubectl get nodes
        NAME                                           STATUS   ROLES           AGE    VERSION
        kubernetes-control-plane.local.lanathome.org   Ready    control-plane   613d   v1.35.12
        kubernetes-worker-node1.local.lanathome.org    Ready    <none>          613d   v1.34.13
        kubernetes-worker-node2.local.lanathome.org    Ready    <none>          613d   v1.34.13
>

Upgrade worker-node1

From the control plane, drain worker-node1:

>
        kubectl drain kubernetes-worker-node1.local.lanathome.org --ignore-daemonsets --delete-emptydir-data
>

Verify the node1 was drained

>
        $ kubectl get nodes
        NAME                                           STATUS                     ROLES           AGE    VERSION
        kubernetes-control-plane.local.lanathome.org   Ready                      control-plane   613d   v1.35.12
        kubernetes-worker-node1.local.lanathome.org    Ready,SchedulingDisabled   <none>          613d   v1.34.13
        kubernetes-worker-node2.local.lanathome.org    Ready                      <none>          613d   v1.34.13
>

On kubernetes-worker-node1.local.lanathome.org

>
        sudo sed -i 's/v1\.34/v1.35/g' /etc/yum.repos.d/kubernetes.repo
>

>
        sudo dnf clean all
        sudo dnf install -y kubeadm-1.35.* --disableexcludes=kubernetes
        sudo kubeadm upgrade node
>

>
        sudo dnf install -y kubelet-1.35.* kubectl-1.35.* --disableexcludes=kubernetes
        sudo systemctl daemon-reload
        sudo systemctl restart kubelet
>

From the control plane, uncordon worker-node1

>
        kubectl uncordon kubernetes-worker-node1.local.lanathome.org
>

>
        sudo dnf install -y https://tumbleweed.opensuse.org/download/repositories/isv:/kubernetes:/core:/stable:/v1.34:/build/rpm/x86_64/kubeadm-1.34.13-150500.1.3.x86_64.rpm --disableexcludes=kubernetes
>

>
        sudo kubeadm upgrade node
>



>
        sudo dnf install -y https://tumbleweed.opensuse.org/download/repositories/isv:/kubernetes:/core:/stable:/v1.34:/build/rpm/x86_64/kubelet-1.34.13-150500.1.3.x86_64.rpm --disableexcludes=kubernetes
>

>
        sudo dnf install -y https://tumbleweed.opensuse.org/download/repositories/isv:/kubernetes:/core:/stable:/v1.34:/build/rpm/x86_64/kubectl-1.34.13-150500.1.3.x86_64.rpm --disableexcludes=kubernetes
>
        sudo systemctl daemon-reload
        sudo systemctl restart kubelet
>

From the control plane, uncordon worker-node1

>
        kubectl uncordon kubernetes-worker-node1.local.lanathome.org
>

>
        kubectl get nodes
        NAME                                           STATUS   ROLES           AGE    VERSION
        kubernetes-control-plane.local.lanathome.org   Ready    control-plane   613d   v1.34.13
        kubernetes-worker-node1.local.lanathome.org    Ready    <none>          613d   v1.34.13
        kubernetes-worker-node2.local.lanathome.org    Ready    <none>          613d   v1.33.13
>


