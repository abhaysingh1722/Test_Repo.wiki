
# Building service-catalog

The instructions provided below specify the steps to build service-catalog version 0.1.9 on Linux on IBM Z for the following distributions:

* RHEL (7.3, 7.4)
* SLES (12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10, 18.04)

### Prerequisites
* Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.3, 7.4)
   ```
   sudo yum install -y git make       
   ```
* SLES (12 SP2, 12 SP3)
   ```
   sudo zypper install -y git make  
   ```
* Ubuntu (16.04, 17.10, 18.04)
   ```    
   sudo apt-get update
   sudo apt-get install -y git make 
   ```

#### Step 2: Build and install service-catalog

* Setup Environment variable and source folder to build the package
   ```
   export GOPATH=/<source_root>/
   ```
* Download service-catalog source code
   ```
   mkdir -p $GOPATH/src/github.com/kubernetes-incubator
   cd $GOPATH/src/github.com/kubernetes-incubator
   git clone https://github.com/kubernetes-incubator/service-catalog.git
   cd service-catalog
   git checkout v0.1.14
   ```
* Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/build/build-image/Dockerfile`

   ```diff
   @@ -12,16 +12,23 @@

    # See the License for the specific language governing permissions and
    # limitations under the License.

   -FROM golang:GO_VERSION
   +FROM s390x/golang:GO_VERSION

    # Install dep as root
   -ENV DEP_VERSION=v0.4.1
   -RUN curl -sSL -o /usr/local/bin/dep https://github.com/golang/dep/releases/download/$DEP_VERSION/dep-linux-amd64 && \
   -    chmod +x /usr/local/bin/dep
   +RUN go get -u -v github.com/golang/dep/cmd/dep && \
   +       ln -s /go/bin/dep /usr/local/bin/dep

    # Install etcd
   -RUN curl -sSL https://github.com/coreos/etcd/releases/download/v3.1.10/etcd-v3.1.10-linux-amd64.tar.gz \
   -    | tar -vxz -C /usr/local/bin --strip=1 etcd-v3.1.10-linux-amd64/etcd
   +ENV ETCD_DATA_DIR=/data ETCD_UNSUPPORTED_ARCH=s390x
   +RUN mkdir -p /src/github.com/coreos \
   +    && cd /src/github.com/coreos \
   +    && rm -rf etcd \
   +    && git clone https://github.com/coreos/etcd \
   +    && cd etcd \
   +    && git checkout v3.1.10 \
   +    && mkdir -p /data \
   +    && ./build \
   +    && cd bin && cp -rf etcd etcdctl /usr/bin/

    # Install the golint, use this to check our source for niceness
    RUN go get -u github.com/golang/lint/golint

   @@ -32,7 +39,7 @@ ENV PATH=$PATH:/vlinker/bin

   # Install the azure client, used to publish svcat binaries
   ENV AZCLI_VERSION=2.0.25
   -RUN apt-get update && apt-get install -y python-pip && \
   +RUN apt-get update && apt-get install -y python-pip libpq-dev python-dev libxml2-dev libxslt1-dev libldap2-dev libsasl2-dev libffi-dev libssl-dev && \
      rm -rf /var/lib/apt/lists/*
   RUN pip install --disable-pip-version-check --no-cache-dir --upgrade cryptography azure-cli==${AZCLI_VERSION}


   ```

* Build service-catalog
   ```
   cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
   make build ARCH=s390x
   ```		
   _**Note:** `make build ARCH=s390x` will build all executables and place them in the bin directory.These will allow you to build and test service-catalog components within a Docker container._
   
   
* Build service-catalog client, svcat:
   ```
   cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
   make svcat ARCH=s390x
   export PATH=$GOPATH/src/github.com/kubernetes-incubator/service-catalog/bin/svcat:$PATH
   ```		
   _**Note:** `make svcat ARCH=s390x` will do the basic build of the service catalog._   

#### Step 3: Testing (Optional)
      
* Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/Makefile`

   ```diff
   @@ -258,7 +258,7 @@ test-unit-native: check-go
   
    test-unit: .init build
           @echo Running tests:
   -       $(DOCKER_CMD) go test -race $(UNIT_TEST_FLAGS) \
   +       $(DOCKER_CMD) go test  $(UNIT_TEST_FLAGS) \
             $(addprefix $(SC_PKG)/,$(TEST_DIRS)) $(UNIT_TEST_LOG_FLAGS)
   
   
    test-integration: .init $(scBuildImageTarget) build
   ```

* Run test cases
   ```
   cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
   make test-unit ARCH=s390x
   ```

#### Step 4: Deploy service-catalog to Kubernetes

Use the catalog chart to deploy the service-catalog into your cluster.
		
* Prerequisites 

     * Helm -- Instructions for install Helm can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Helm). Ensure that Step 4: Tiller Installation (In-Cluster Installation) is followed to install Helm inside kubernetes cluster .

* Create service-catalog docker image for s390x

     * Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/Makefile`
     ```diff
	@@ -334,7 +334,6 @@ define build-and-tag # (service, image, mutable_image, prefix)
		 
			# -i.bak is required for cross-platform compat: https://stackoverflow.com/questions/5694228/sed-in-place-flag-that-works-both-on-mac-b
	sd-and-linux
			sed -i.bak "s|BASEIMAGE|$(BASEIMAGE)|g" $(tmp_build_path)/Dockerfile
			rm $(tmp_build_path)/Dockerfile.bak
	-       docker run --rm --privileged multiarch/qemu-user-static:register --reset
			docker build -t $(2) $(tmp_build_path)
			docker tag $(2) $(3)
			rm -rf $(tmp_build_path)

     ```
        
     * Build service-catalog docker image for s390x
     ```bash
     cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
     make images ARCH=s390x
     ```
     _**Note:** `make images ARCH=s390x` will create `service-catalog-s390x:canary` and `user-broker-s390x:canary` docker images._
 
* Install service-catalog

     * Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/charts/catalog/templates/apiserver-deployment.yaml`
	 
     ```diff
	@@ -96,7 +96,7 @@ spec:
			   timeoutSeconds: 2
		   {{- if and (eq .Values.apiserver.storage.type "etcd") .Values.apiserver.storage.etcd.useEmbedded }}
		   - name: etcd
	-        image: quay.io/coreos/etcd:latest
	+        image: gcr.io/google_containers/etcd-s390x:3.1.11
			 imagePullPolicy: Always
			 resources:
			   requests:

     ```
    
     * Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/charts/catalog/values.yaml`

     ```diff
    @@ -1,6 +1,6 @@
	
		# Default values for Service Catalog
		# service-catalog image to use
	-	image: quay.io/kubernetes-service-catalog/service-catalog:v0.1.14
	+	image: quay.io/kubernetes-service-catalog/service-catalog-s390x:v0.1.14
		# imagePullPolicy for the service-catalog; valid values are "IfNotPresent",
		# "Never", and "Always"
		imagePullPolicy: Always
		# determines whether the API server should be registered with the kube-aggregator
		useAggregator: true
		## If true, create & use RBAC resources


     ```
     * Install service-catalog using Helm
     ```
     cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
     helm install charts/catalog \
     --name catalog --namespace catalog
     ```

     _**Note:** The helm chart will launch service-catalog controller-manager and an etcd server in the same pod as the service-catalog API server._
	
#### References: 
https://github.com/kubernetes-incubator/service-catalog/
