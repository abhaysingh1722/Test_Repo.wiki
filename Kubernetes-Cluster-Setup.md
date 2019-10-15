# Kubernetes-Cluster

The instructions provided below specify the steps to setup  Kubernetes version v1.13.2 on Linux on IBM Z for the following distributions _**only for our reference**_:
* RHEL 7.5, 7.6, 7.7
* SLES 12 SP4, 15, 15 SP1
* Ubuntu 16.04, 18.04

_**General Notes:**_
* _When following the steps below please use a super permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _These steps were based on the previous reference Kubernetes recipe, and updated at the time using [kubernetes.io](https://kubernetes.io/docs/setup/independent/install-kubeadm/)._

### Prerequisites: 
* Docker -- (Refer instructions mentioned [here](https://www.ibm.com/developerworks/linux/linux390/docker.html) for RHEL docker installation). Docker is available in repo for both SLES and Ubuntu.
```
systemctl enable docker.service
```

## Step 1: Building Kubernetes
#### 1.1) Install following dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*	RHEL (7.5, 7.6, 7.7)
	```bash
	cat <<EOF > /etc/yum.repos.d/kubernetes.repo
	[kubernetes]
	name=Kubernetes
	baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-s390x
	enabled=1
	gpgcheck=1
	repo_gpgcheck=1
	gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
	exclude=kube*
	EOF

	setenforce 0
	sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

	yum install -y kubelet-1.13.2 kubeadm-1.13.2 kubectl-1.13.2 --disableexcludes=kubernetes

	systemctl enable --now kubelet
	```
  
*	SLES (12 SP4, 15, 15 SP1)
	```bash
	sudo zypper install curl git gcc gcc-c++ which iptables make wget 
	```
	
	* 	Install Go (Copied off of current Go [recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go))
		```bash
		wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/build_go.sh
		bash build_go.sh
	
	    cd $SOURCE_ROOT
	    wget https://dl.google.com/go/go1.11.5.linux-s390x.tar.gz	# Or any newer version from their repo
	    tar -C /usr/local -xzf go1.11.5.linux-s390x.tar.gz
	    export PATH=$PATH:/usr/local/go/bin
	    export GOPATH=$SOURCE_ROOT
	    ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
		```

	*	Download Kubernetes s390x tar file. (You can download latest version kubernetes binary)
		```bash
		cd $SOURCE_ROOT
		wget https://dl.k8s.io/v1.13.2/kubernetes-server-linux-s390x.tar.gz
		tar -xvf kubernetes-server-linux-s390x.tar.gz
		export PATH=$GOPATH/kubernetes/server/bin/:$PATH
		```

	*	Install etcd  (Copied off of current etcd [recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd))  
		Make sure etcd binary is available in `PATH` environment variable.
		```
		wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/etcd/build_etcd.sh
		bash build_etcd.sh
		
		cd $SOURCE_ROOT
		mkdir -p $GOPATH/src/github.com/coreos
		cd $GOPATH/src/github.com/coreos
		git clone git://github.com/coreos/etcd
		cd etcd
		git checkout v3.3.12
		./build
		mkdir -p $GOPATH/etcd_temp
		export ETCD_DATA_DIR=$GOPATH/etcd_temp
		export PATH=$GOPATH/src/github.com/coreos/etcd/bin/:$PATH
		export ETCD_UNSUPPORTED_ARCH=s390x
		export KUBE_ENABLE_CLUSTER_DNS=true
		```
	
	*	Download Flannel CNI binaries (flannel CNI plugins can be found [here](https://github.com/containernetworking/))
		```
		cd $SOURCE_ROOT
		mkdir -p /opt/cni/bin
		mkdir -p /etc/cni/net.d

		wget https://github.com/containernetworking/plugins/releases/download/v0.7.5/cni-plugins-s390x-v0.7.5.tgz
		wget https://github.com/containernetworking/cni/releases/download/v0.6.0/cni-s390x-v0.6.0.tgz
		tar -xzvf cni-plugins-s390x-v0.7.5.tgz -C /opt/cni/bin
		tar -xzvf cni-s390x-v0.6.0.tgz -C /opt/cni/bin
		```
	
	*	Setup kubelet service
		```bash
		ln -s $SOURCE_ROOT/kubernetes/server/bin/kubelet /usr/bin/kubelet
		```

		Create `/etc/systemd/system/kubelet.service`
		```service
		[Unit]
		Description=Kubernetes Kubelet
		Documentation=https://github.com/kubernetes/kubernetes

		[Service]
		ExecStartPre=/bin/mkdir -p /etc/kubernetes/manifests
		ExecStart=/usr/bin/kubelet \
		--kubeconfig=/etc/kubernetes/kubelet.conf \
		--root-dir=/root \
		--pod-manifest-path=/etc/kubernetes/manifests \
		--allow-privileged=true \
		--network-plugin=cni \
		--cni-conf-dir=/etc/cni/net.d \
		--cni-bin-dir=/opt/cni/bin \
		--v=9
		Restart=on-failure
		RestartSec=5

		[Install]
		WantedBy=multi-user.target
		```

		```bash
		systemctl daemon-reload
		```

*	Ubuntu (16.04, 18.04)
	```bash
	apt-get update && apt-get install -y apt-transport-https curl firewalld
	curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
	echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
	apt-get update
	apt-get install -y kubelet kubeadm kubectl
	apt-mark hold kubelet kubeadm kubectl
	```

#### 1.2) Create cluster using kubeadm
Note: Followed the instructions from [kubernetes.io](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/).

* Initializing master

```bash
sudo sed -i '/ swap / s/^/#/' /etc/fstab 	# Only for SLES
swapoff -a
kubeadm init --pod-network-cidr=10.244.0.0/16
```
```
sudo firewall-cmd --zone=public --add-port=6443/tcp --permanent
sudo firewall-cmd --zone=public --add-port=10250/tcp --permanent
```

To start using your cluster, you need to run (as a regular user):
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

* Installing a pod network (flannel)
```bash
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/2140ac876ef134e0ed5af15c65e414cf26827915/Documentation/kube-flannel.yml
```

You can confirm that it is working by checking that the coredns pod is Running in the output of `kubectl get pods --all-namespaces`

By default, your cluster will not schedule pods on the master for security reasons. If you want to be able to schedule pods on the master, run:
```
kubectl taint nodes --all node-role.kubernetes.io/master-
```

Some basic commands:
```
To check services run - kubectl get services
To check deployment run - kubectl get deployments
To delete services run - kubectl delete svc <service-name>
To delete deployment run - kubectl delete deployment <deployment-name>
```

[https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/)