# Building Calico

The instructions specify the steps to build `Calico` version [v3.2.0](https://docs.projectcalico.org/v3.2/releases/) on Linux on IBM Z  for following distributions:

*    RHEL (7.3, 7.4, 7.5)
*    SLES 12 SP3
*    Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _`<host_run_etcd_ip>` and `<host-ip>` will be referred to the IP address of the host where etcd service is run._

* _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._

* _While running build or tests, errors like `Error: No such container: calico-etcd-ssl   Makefile:369: recipe for target 'stop-etcd' failed   make[1]: [stop-etcd] Error 1 (ignored)` might be seen and can be simply ignored. These are some extra checks for checking previously running containers and tries to stop and remove them in case they are already running._


### Building Calico
### 1. Install the system dependencies

* RHEL (7.3, 7.4, 7.5)
  ```shell
  sudo yum install curl git wget tar gcc glibc-static.s390x make which
  ```
  * Docker -- Instructions for installation of Docker for Rhel (7.3, 7.4, 7.5) can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
 
* SLES 12 SP3
  ```shell
  sudo zypper install curl git wget tar gcc glibc-static.s390x make which
  ```
  * Docker -- Instructions for installation of Docker for SLES 12 SP3 can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
 
* Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get update
  sudo apt-get install git curl tar gcc wget make
  ```
  * Docker -- Instructions for installation of Docker for Ubuntu (16.04, 18.04) can be found [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository).
  
_**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.

### 2. Install `Go` and  `etcd` as prerequisites
#### 2.1 Install `Go 1.10.1`
  ```shell
  cd /<source_root>/
  wget https://storage.googleapis.com/golang/go1.10.1.linux-s390x.tar.gz
  tar -xzf go1.10.1.linux-s390x.tar.gz
  ```
  Add ``/<source_root>/go/bin`` to the ``PATH`` environment variable. You can do this by adding this line to your .profile file:
  ```shell
  export PATH=$PATH:/<source_root>/go/bin
  ```
  Redirect the ``GOROOT`` environment variable to ``/<source_root>/go`` by doing this:
  ```shell
  export GOROOT=/<source_root>/go
  ```
  For RHEL and SLES, export CC as
  ```shell
  export CC=gcc
  ```
  
#### 2.2 Install `etcd v3.3.7`
  ```shell
  cd /<source_root>/
  mkdir -p /<source_root>/src/github.com/coreos
  cd /<source_root>/src/github.com/coreos
  git clone git://github.com/coreos/etcd
  cd etcd
  git checkout v3.3.7
  ```
  Set ``GOPATH`` and ``ETCD_DATA_DIR``:
  ```shell
  cd /<source_root>/
  export GOPATH=/<source_root>/
  mkdir -p /<source_root>/etcd_temp
  export ETCD_DATA_DIR=/<source_root>/etcd_temp
  export ETCD_UNSUPPORTED_ARCH=s390x
  ```
  Build etcd using following commands:
  ```shell
  cd /<source_root>/src/github.com/coreos/etcd
  ./build
  ```

### 3. Build `calicoctl` and  `calico/node` image

#### 3.1 Build `go-build`
* This builds a docker image `calico/go-build` that is used to build other components
  ```shell
  cd /<source_root>/
  git clone https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
  cd $GOPATH/src/github.com/projectcalico/go-build
  git checkout remotes/origin/v0.17
  ```

* Then  build `calico/go-build-s390x` image
  ```shell
  ARCH=s390x make build
  docker tag calico/go-build:latest-s390x calico/go-build-s390x:latest
  docker tag calico/go-build:latest-s390x calico/go-build:latest
  docker tag calico/go-build:latest-s390x calico/go-build:v0.17
  ```

#### 3.2 Build `calicoctl` binary and `calico/ctl` image
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  git checkout v3.2.0
  ```

* Build the `calicoctl` binary and `calico/ctl` image
  ```bash
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  ARCH=s390x make calico/ctl
  ```

#### 3.3 Build `bird`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
  cd $GOPATH/src/github.com/projectcalico/bird
  git checkout v0.3.2
  ```
  
* Create `Dockerfile-s390x` with following content
  ```bash
  FROM s390x/alpine:3.8
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  RUN apk update
  RUN apk add alpine-sdk linux-headers autoconf flex bison ncurses-dev readline-dev

  WORKDIR /code
  ```
  
* Modify `build.sh` as follows
   ```diff
   @@ -14,6 +14,10 @@ if [ $ARCH = ppc64le ]; then
        ARCHTAG=-ppc64le
   fi

   +if [ $ARCH = s390x ]; then
   +        ARCHTAG=-s390x
   +fi
   +
   DIST=dist/$ARCH

   docker build -t birdbuild$ARCHTAG -f Dockerfile$ARCHTAG .
   ```

* Run `build.sh` to build 3 executable files (in `dist/s390x/`)
  ```shell
  ARCH=s390x ./build.sh
  ```
  
* Tag calico/bird image
  ```shell
  docker tag birdbuild-s390x:latest calico/bird:v0.3.2-s390x
  docker tag birdbuild-s390x:latest calico/bird:latest
  ```

#### 3.4 Build `confd`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
  cd $GOPATH/src/github.com/projectcalico/confd
  git checkout v3.2.0
  ```

* Modify `Makefile` as follows
   ```diff
   @@ -47,7 +47,7 @@ RELEASE_BRANCH?=master
   
    CALICO_BUILD = calico/go-build:$(GO_BUILD_VER)
   
   -CALICOCTL_VER=master
   +CALICOCTL_VER=latest
    CALICOCTL_CONTAINER_NAME=calico/ctl:$(CALICOCTL_VER)-$(ARCH)
    K8S_VERSION?=v1.10.4
    ETCD_VER?=v3.3.7
   @@ -230,7 +230,6 @@ bin/calicoctl:
           -docker rm -f calico-ctl
           # Latest calicoctl binaries are stored in automated builds of calico/ctl.
           # To get them, we create (but don't start) a container from that image.
   -       docker pull $(CALICOCTL_CONTAINER_NAME)
           docker create --name calico-ctl $(CALICOCTL_CONTAINER_NAME)
           # Then we copy the files out of the container.  Since docker preserves
           # mtimes on its copy, check the file really did appear, then touch it
   ```
  
* Build the `confd` binaries
  ```bash
  ARCH=s390x make build
  ```

#### 3.5 Build `libnetwork-plugin`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/libnetwork-plugin $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  cd $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  git checkout v1.1.3
  ```

* Modify `Makefile` as follows
   ```diff
   @@ -17,6 +17,13 @@ ifeq ($(ARCH),ppc64le)
           DIND_IMAGE?=ppc64le/docker:dind
    endif
   
   +ifeq ($(ARCH),s390x)
   +       ARCHTAG:=-s390x
   +       GO_BUILD_VER?=latest
   +       BUSYBOX_IMAGE?=s390x/busybox:latest
   +       DIND_IMAGE?=s390x/docker:18.06.0-dind
   +endif
   +
    # Disable make's implicit rules, which are not useful for golang, and slow down the build
    # considerably.
    .SUFFIXES:
   ```

* Create `Dockerfile-s390x` with following content
  ```bash
  FROM s390x/alpine:3.8
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
  ADD dist/s390x/libnetwork-plugin /libnetwork-plugin
  ENTRYPOINT ["/libnetwork-plugin"]
  ```

* Build `libnetwork-plugin`
  ```shell
  ARCH=s390x make calico/libnetwork-plugin-s390x
  ```

#### 3.6 Build `Typha`
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  git checkout v3.2.0
  ```

* Modify `Makefile` as follows
   ```diff
   @@ -217,7 +217,7 @@ $(CONTAINER_NAME): bin/calico-typha-$(ARCH) register
           rm -rf docker-image/bin
           mkdir -p docker-image/bin
           cp bin/calico-typha-$(ARCH) docker-image/bin/
   -       docker build --pull -t $(CONTAINER_NAME):latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
   +       docker build -t $(CONTAINER_NAME):latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
    ifeq ($(ARCH),amd64)
           docker tag $(CONTAINER_NAME):latest-$(ARCH) $(CONTAINER_NAME):latest
    endif
   ```

* Modify `docker-image/Dockerfile.s390x` as follows
   ```diff
   @@ -1,7 +1,7 @@
    ARG QEMU_IMAGE=calico/go-build:latest
    FROM ${QEMU_IMAGE} as qemu
   
   -FROM s390x/alpine:3.8
   +FROM s390x/alpine:3.8 as base
    MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
   
    # Enable non-native builds of this image on an amd64 hosts.
   @@ -12,15 +12,19 @@ COPY --from=qemu /usr/bin/qemu-s390x-static /usr/bin/
   
    # Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
    RUN apk add --update tini
   -ENTRYPOINT ["/sbin/tini", "--"]
   
   -ADD typha.cfg /etc/calico/typha.cfg
   +FROM scratch
   +COPY --from=base /sbin/tini /sbin/tini
   +COPY --from=base /lib/ld-musl-s390x.so.1 /lib/libc.musl-s390x.so.1  /lib/
   
    # Put out binary in /code rather than directly in /usr/bin.  This allows the downstream builds
    # to more easily extract the build artefacts from the container.
   -RUN mkdir /code
    ADD bin/calico-typha-s390x /code/calico-typha
   +ADD typha.cfg /etc/calico/typha.cfg
   +
    WORKDIR /code
   +ENV PATH="$PATH:/code"
   
    # Run Typha by default
   +ENTRYPOINT ["/sbin/tini", "--"]
    CMD ["calico-typha"]
   ```

* Build the binaries and docker image for typha
  ```bash
  cd $GOPATH/src/github.com/projectcalico/typha
  ARCH=s390x make calico/typha
  ```

#### 3.7 Build `felix`

* To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
  ```shell
  git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
  cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
  ```

* Modify `Dockerfile-s390x` as shown below.
  ```diff
  @@ -25,6 +25,11 @@ RUN rm -rf protobuf

   # TODO: Lock this down to specific versions
   # Install gogo, an optimised fork of the Golang generators
  +RUN rm -vrf /go/src/github.com/gogo/protobuf/*
  +RUN go get -d github.com/gogo/protobuf/proto
  +WORKDIR /go/src/github.com/gogo/protobuf
  +RUN git checkout v1.0.0
  +WORKDIR /src
   RUN go get github.com/gogo/protobuf/proto \
          github.com/gogo/protobuf/protoc-gen-gogo \
          github.com/gogo/protobuf/gogoproto \
  ```


* Build and tag docker image `calico/protoc-s390x`
  ```shell
  docker build -t calico/protoc-s390x -f Dockerfile-s390x .
  docker tag calico/protoc-s390x:latest calico/protoc:latest-s390x
  ```

* Build `felix`

  ```shell
  git clone https://github.com/projectcalico/felix $GOPATH/src/github.com/projectcalico/felix
  cd $GOPATH/src/github.com/projectcalico/felix
  git checkout v3.2.0
  ```

* Modify `Makefile` as follows

  ```diff
  @@ -114,7 +114,7 @@ GO_BUILD_VER?=v0.17
   CALICO_BUILD=calico/go-build:$(GO_BUILD_VER)
   ETCD_VERSION?=v3.3.7
   K8S_VERSION?=v1.10.4
  -PROTOC_VER?=v0.1
  +PROTOC_VER?=latest
   PROTOC_CONTAINER ?=calico/protoc:$(PROTOC_VER)-$(BUILDARCH)
  
   FV_ETCDIMAGE?=quay.io/coreos/etcd:$(ETCD_VERSION)-$(BUILDARCH)
  @@ -305,7 +305,7 @@ calico/felix-$(ARCH): bin/calico-felix-$(ARCH) register
          rm -rf docker-image/bin
          mkdir -p docker-image/bin
          cp bin/calico-felix-$(ARCH) docker-image/bin/
  -       docker build --pull -t calico/felix:latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
  +       docker build -t calico/felix:latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
   ifeq ($(ARCH),amd64)
          docker tag calico/felix:latest-$(ARCH) calico/felix:latest
   endif
  ```    

* Modify `docker-image/Dockerfile.s390x` as follows
  ```diff
  @@ -1,7 +1,7 @@
   ARG QEMU_IMAGE=calico/go-build:latest
   FROM ${QEMU_IMAGE} as qemu
  
  -FROM s390x/alpine:3.6
  +FROM s390x/alpine:3.8 as base
   MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
  
   # Enable non-native builds of this image on an amd64 hosts.
  @@ -10,13 +10,10 @@ MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/communi
   # when running on a kernel >= 4.8, this will become less relevant
   COPY --from=qemu /usr/bin/qemu-s390x-static /usr/bin/
  
  -
  -# Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
   RUN apk --no-cache add --update tini
  -ENTRYPOINT ["/sbin/tini", "--"]
  
   # Install Felix's dependencies.
  -RUN apk --no-cache add ip6tables ipset iputils iproute2 conntrack-tools
  +RUN apk --no-cache add ip6tables ipset iputils iproute2 conntrack-tools file
  
   ADD felix.cfg /etc/calico/felix.cfg
   ADD calico-felix-wrapper usr/bin
  @@ -24,9 +21,19 @@ ADD calico-felix-wrapper usr/bin
   # Put out binary in /code rather than directly in /usr/bin.  This allows the downstream builds
   # to more easily extract the Felix build artefacts from the container.
   RUN mkdir /code
  -ADD bin/calico-felix /code
  -WORKDIR /code
  +ADD bin/calico-felix-s390x /code/calico-felix
   RUN ln -s /code/calico-felix /usr/bin
  
  +# final image just copies everything over
  +# do NOT do any RUN commands in the final image
  +FROM scratch
  +
  +COPY --from=base / /
  +
  +WORKDIR /code
  +
  +# Since our binary isn't designed to run as PID 1, run it via the tini init daemon.
  +ENTRYPOINT ["/sbin/tini", "--"]
  +
   # Run felix by default
   CMD ["calico-felix-wrapper"]
  ```

* Build the felix binaries
  ```bash
  cd $GOPATH/src/github.com/projectcalico/felix
  ARCH=s390x make image
  ```

#### 3.8 Build `calico-bgp-daemon`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/calico-bgp-daemon $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  cd $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  git checkout v0.2.1
  ```
* Modify `Makefile` as shown below
  ```diff
  @@ -21,10 +21,14 @@ vendor: glide.yaml
  
   binary: dist/calico-bgp-daemon
  
  -dist/gobgp:
  +gobgp:
  +       git clone -b v1.33 https://github.com/osrg/gobgp gobgp
  +dist/gobgp: gobgp
          mkdir -p $(@D)
          docker run --rm -v $(CURDIR)/dist:/go/bin \
  -       -e LOCAL_USER_ID=$(LOCAL_USER_ID) \
  +       -v $(CURDIR)/gobgp:/go/src/github.com/osrg/gobgp \
  +       -w /go/src/github.com/osrg/gobgp \
  +       -e LOCAL_USER_ID=0 \
          $(CALICO_BUILD) go get -v github.com/osrg/gobgp/gobgp
  
   dist/calico-bgp-daemon: $(SRC_FILES) vendor
  ```
_**Note:**_ While using above `diff` to modify `Makefile`, make sure to remove all white-spaces before the text to be added and add a single TAB instead. Otherwise, the `make` command might give error as `missing separator (did you mean TAB instead of 8 spaces?)`.
  
* Modify `Dockerfile` to change `FROM alpine:3.4` to `FROM s390x/alpine:3.6` and run  

  ```shell
  make build-containerized
  ```

#### 3.9 Build image `calico/node`
* Download the source
  ```shell
  git clone https://github.com/projectcalico/node $GOPATH/src/github.com/projectcalico/node
  cd $GOPATH/src/github.com/projectcalico/node
  git checkout v3.2.0
  ```

* Modify `Makefile` as follows
  ```diff
  @@ -78,13 +78,13 @@ CALICO_BUILD?=calico/go-build:$(GO_BUILD_VER)
   CALICO_GIT_VER := $(shell git describe --tags --dirty --always)
  
   # Versions and location of dependencies used in the build.
  -BIRD_VER?=v0.3.2-13-g17d14e60
  +BIRD_VER?=v0.3.2
   BIRD_IMAGE ?= calico/bird:$(BIRD_VER)-$(ARCH)
  
   # Versions and locations of dependencies used in tests.
  -CALICOCTL_VER?=master
  -CNI_VER?=master
  -RR_VER?=master
  +CALICOCTL_VER?=latest
  +CNI_VER?=latest
  +RR_VER?=latest
   TEST_CONTAINER_NAME_VER?=latest
   CTL_CONTAINER_NAME?=calico/ctl:$(CALICOCTL_VER)-$(ARCH)
   RR_CONTAINER_NAME ?= calico/routereflector:$(RR_VER)
  @@ -93,7 +93,7 @@ ETCD_VERSION?=v3.3.7
   # If building on amd64 omit the arch in the container name.  Fixme!
   ETCD_IMAGE?=quay.io/coreos/etcd:$(ETCD_VERSION)
   ifneq ($(BUILDARCH),amd64)
  -        ETCD_IMAGE=$(ETCD_IMAGE)-$(ARCH)
  +       ETCD_IMAGE=quay.io/coreos/etcd:v3.3.7-$(ARCH)
   endif
  
   K8S_VERSION?=v1.10.4
  @@ -221,7 +221,7 @@ $(NODE_CONTAINER_CREATED): register ./Dockerfile.$(ARCH) $(NODE_CONTAINER_FILES)
          docker run --rm -v $(CURDIR)/dist/bin:/go/bin:rw $(CALICO_BUILD) /bin/sh -c "\
            echo; echo calico-node-$(ARCH) -v;         /go/bin/calico-node-$(ARCH) -v; \
          "
  -       docker build --pull -t $(BUILD_IMAGE):latest-$(ARCH) . --build-arg BIRD_IMAGE=$(BIRD_IMAGE) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --build-arg ver=$(CALICO_GIT_VER) -f ./Dockerfile.$(ARCH)
  +       docker build -t $(BUILD_IMAGE):latest-$(ARCH) . --build-arg BIRD_IMAGE=$(BIRD_IMAGE) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --build-arg ver=$(CALICO_GIT_VER) -f ./Dockerfile.$(ARCH)
   ifeq ($(ARCH),amd64)
          docker tag $(BUILD_IMAGE):latest-$(ARCH) $(BUILD_IMAGE):latest
   endif
  @@ -348,7 +348,6 @@ stop-k8s-apiserver:
   # variables.  These are used for the STs.
   dist/calicoctl:
          -docker rm -f calicoctl
  -       docker pull $(CTL_CONTAINER_NAME)
          docker create --name calicoctl $(CTL_CONTAINER_NAME)
          docker cp calicoctl:calicoctl dist/calicoctl && \
            test -e dist/calicoctl && \
  @@ -357,7 +356,6 @@ dist/calicoctl:
  
   dist/calico-cni-plugin dist/calico-ipam-plugin:
          -docker rm -f calico-cni
  -       docker pull calico/cni:$(CNI_VER)
          docker create --name calico-cni calico/cni:$(CNI_VER)
          docker cp calico-cni:/opt/cni/bin/calico dist/calico-cni-plugin && \
            test -e dist/calico-cni-plugin && \
  @@ -373,7 +371,6 @@ busybox.tar:
          docker save --output busybox.tar $(ARCH)/busybox:latest
  
   routereflector.tar:
  -       -docker pull $(RR_CONTAINER_NAME)
          docker save --output routereflector.tar $(RR_CONTAINER_NAME)
  
   workload.tar:
  ```

* Get the yaml binary if not installed, needed for building `calico/node`
  ```shell
  go get gopkg.in/mikefarah/yq.v1
  cd $GOPATH/bin
  ln -s yq.v1 yaml
  export PATH=$PATH:$GOPATH/bin
  ```

* Modify `Dockerfile.s390x` as follows
  ```diff
  @@ -35,7 +35,6 @@ COPY --from=qemu /usr/bin/qemu-${ARCH}-static /usr/bin/
   RUN apk add --no-cache ip6tables ipset iputils iproute2 conntrack-tools runit file
  
   # Copy our bird binaries in
  -COPY --from=bird /bird* /bin/
  
   # Copy in the filesystem - this contains felix, calico-bgp-daemon etc...
   COPY filesystem/ /
  ```

* Build `calico/node`
  ```shell
  mkdir -p filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/confd/bin/confd-s390x $GOPATH/src/github.com/projectcalico/node/filesystem/bin/confd
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* $GOPATH/src/github.com/projectcalico/node/filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/felix/bin/calico-felix-s390x $GOPATH/src/github.com/projectcalico/node/filesystem/bin/calico-felix
  cp $GOPATH/src/github.com/projectcalico/calico-bgp-daemon/dist/* $GOPATH/src/github.com/projectcalico/node/filesystem/bin/
  cp $GOPATH/src/github.com/projectcalico/libnetwork-plugin/dist/s390x/libnetwork-plugin $GOPATH/src/github.com/projectcalico/node/filesystem/bin/
  ARCH=s390x make calico/node
  ```

#### 3.10 Start `calico/node`

* First start `etcd` in background that is required for running `calico/node`
  ```shell
  cd $GOPATH/src/github.com/coreos/etcd
  ./bin/etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379 &
  ```

* Tag image `calico/node` to `quay.io/calico/node`
  ```shell
  docker tag calico/node:latest-s390x quay.io/calico/node-s390x:v3.2.0
  docker tag calico/node:latest-s390x calico/node
  ```

* Start `calico/node`
  ```shell
  cd  $GOPATH/src/github.com/projectcalico/calico/calico_node
  sudo ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=quay.io/calico/node-s390x:v3.2.0
  ```

Check the output and confirm  that `calico/node` is  successfully started.

### 4. Calico testcases (Optional)

* Build `etcd`

  ```
  cd $GOPATH/src/github.com/projectcalico/
  git clone https://github.com/coreos/etcd
  cd etcd
  git checkout v3.3.7
  ```
  
  Modify `Dockerfile-release` for s390x
  ```diff
  @@ -1,7 +1,8 @@
  -FROM alpine:latest
  +FROM s390x/alpine:3.8
  
  -ADD etcd /usr/local/bin/
  -ADD etcdctl /usr/local/bin/
  +ADD bin/etcd /usr/local/bin/
  +ADD bin/etcdctl /usr/local/bin/
  +ENV ETCD_UNSUPPORTED_ARCH=s390x
   RUN mkdir -p /var/etcd/
   RUN mkdir -p /var/lib/etcd/
  
  ```
  
  Then build etcd and image
  
  ```
  ./build
  docker build -f Dockerfile-release  -t quay.io/coreos/etcd .
  cd bin
  tar cvf etcd-v3.3.7-linux-s390x.tar etcd etcdctl
  gzip etcd-v3.3.7-linux-s390x.tar
  docker tag quay.io/coreos/etcd:latest quay.io/coreos/etcd:v3.3.7-s390x
  ```

* Build CNI plugins binaries and CNI image

    ```
    sudo mkdir -p /opt/cni/bin
    git clone https://github.com/projectcalico/cni-plugin.git $GOPATH/src/github.com/projectcalico/cni-plugin
    cd $GOPATH/src/github.com/projectcalico/cni-plugin
    git checkout v3.2.0
    ARCH=s390x make image
    sudo cp bin/s390x/* /opt/cni/bin
    docker tag calico/cni:latest-s390x calico/cni:latest
	docker tag calico/cni:latest quay.io/calico/cni-s390x:v3.2.0
    ```

* Build `Confd v3.1.1` Image
    ```
	git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd-v3.1.3
	cd $GOPATH/src/github.com/projectcalico/confd-v3.1.3
	git checkout v3.1.3
    ```
	
	Create `Dockerfile-s390x` with following content
	```diff
	FROM s390x/alpine:3.6
	MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
	
	# Copy in the binary.
	ADD bin/confd /bin/confd
	```
	
	Build confd image
    ```
	cd $GOPATH/src/github.com/projectcalico/confd-v3.1.3
	ARCH=s390x make container
	docker tag calico/confd-s390x:latest calico/confd:v3.1.1-s390x
    ```

* Build `calico/routereflector`

  ```shell
  git clone https://github.com/projectcalico/routereflector.git $GOPATH/src/github.com/projectcalico/routereflector
  cd $GOPATH/src/github.com/projectcalico/routereflector
  git checkout v0.6.3
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* image/
  ```
  
  Modify `Makefile` as follows
  ```diff
  @@ -35,7 +35,7 @@ ifeq ($(ARCH),x86_64)
   endif
  
   CONTAINER_NAME=calico/routereflector
  -GO_BUILD_VER ?= v0.16
  +GO_BUILD_VER ?= v0.17
  
  
   .PHONY: clean image
  @@ -100,7 +100,6 @@ dist/confd-$(ARCH): dist
          -docker rm -f calico-confd
          # Latest confd binaries are stored in automated builds of calico/confd.
          # To get them, we create (but don't start) a container from that image.
  -       docker pull $(CONFD_CONTAINER_NAME)
          docker create --name calico-confd $(CONFD_CONTAINER_NAME)
          # Then we copy the files out of the container.  Since docker preserves
          # mtimes on its copy, check the file really did appear, then touch it
  ```

  Build the routereflector 
  
  ```
  cd $GOPATH/src/github.com/projectcalico/routereflector
  ARCH=s390x make image
  docker tag calico/routereflector:latest-s390x calico/routereflector:latest
  ```
  
* Build `calico/dind`

  ```
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
  ```
  Build the dind
  
  ```
  docker build -t calico/dind -f Dockerfile-s390x .
  ```
  
* Build `calico/test`

  ```
  cd $GOPATH/src/github.com/projectcalico/node/calico_test/
  mkdir pkg
  cp $GOPATH/src/github.com/projectcalico/etcd/bin/etcd-v3.3.7-linux-s390x.tar.gz pkg
  ```
  
  Create `Dockerfile.s390x.calico_test` with following content
  ```
  FROM s390x/docker:18.03.0
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
  
  RUN apk add --update python python-dev py2-pip py-setuptools openssl-dev libffi-dev tshark \
          netcat-openbsd iptables ip6tables iproute2 iputils ipset curl && \
          echo 'hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4' >> /etc/nsswitch.conf && \
          rm -rf /var/cache/apk/*
  
  COPY requirements.txt /requirements.txt
  RUN pip install -r /requirements.txt
  
  RUN apk update \
  &&   apk add ca-certificates wget \
  &&   update-ca-certificates
  
  # Install etcdctl
  COPY pkg /pkg/
  RUN tar -xzf pkg/etcd-v3.3.7-linux-s390x.tar.gz -C /usr/local/bin/
  
  # The container is used by mounting the code-under-test to /code
  WORKDIR /code/
  ``` 

* Run the test cases

  ```shell
  cd $GOPATH/src/github.com/projectcalico/node/workload
  docker pull s390x/busybox
  docker tag s390x/busybox busybox
  docker pull s390x/nginx
  docker tag s390x/nginx nginx
  docker tag quay.io/coreos/etcd quay.io/coreos/etcd:v3.3.7
  ```
  
  Create `Dockerfile.s390x` with following content
  ```shell
  FROM s390x/alpine:3.8
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
  RUN apk add --no-cache \
      python \
      netcat-openbsd
  COPY udpping.sh tcpping.sh responder.py /code/
  WORKDIR /code/
  RUN chmod +x udpping.sh && chmod +x tcpping.sh
  CMD ["python", "responder.py"]
  ```
  
  _**Note:**_ While running below command for running tests, make sure `etcd` and `calico-node` are not running already. Kill `etcd` process and Stop `calico-node` container using following commands:
  ```
  sudo pkill etcd
  docker rm -f calico-node
  ```
  Execute test cases
  ```
  cd $GOPATH/src/github.com/projectcalico/node
  ARCH=s390x make st
  ```
  Expected output for successful test case results:
  ```
  XML: /code/nosetests.xml
  [success] 5.57% tests.st.ipam.test_ipam.MultiHostIpam.test_pool_wrap_1: 335.9838s
  [success] 5.04% tests.st.ipam.test_ipam.MultiHostIpam.test_pool_wrap_0: 304.1205s
  [success] 4.93% tests.st.policy.test_profile.MultiHostMainline.test_rules_source_ip_sets: 297.0882s
  .
  .
  .
  [success] 0.02% tests.st.calicoctl.test_node_status.TestNodeStatus.test_node_status_fails: 0.9185s
  [success] 0.01% tests.st.calicoctl.test_node_checksystem.TestNodeCheckSystem.test_node_checksystem: 0.8531s
  [success] 0.01% tests.st.calicoctl.test_node_run.TestNodeRun.test_node_run_dryrun: 0.4538s
  ----------------------------------------------------------------------
  Ran 93 tests in 6525.644s
  
  OK (SKIP=9)
  make stop-etcd
  make[1]: Entering directory '/home/ubuntu/calico320/src/github.com/projectcalico/node'
  "Build dependency versions"
  BIRD_VER              = v0.3.2    
  "Test dependency versions"
  CNI_VER               = latest    
  RR_VER                = latest    
  "Calico git version"
  CALICO_GIT_VER        = v3.2.0-dirty
  calico-etcd
  make[1]: Leaving directory '/home/ubuntu/calico320/src/github.com/projectcalico/node'
  ```
  _**Note:**_ If `test_felix_gateway` tests fail for Rhel(7.3, 7.4, 7.5), this might be due to `firewalld` service being active. Stop the same, restart docker and then rerun the tests.

### 5. Calico Integration

#### 5.1 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 5.2 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)


### References:
https://github.com/projectcalico