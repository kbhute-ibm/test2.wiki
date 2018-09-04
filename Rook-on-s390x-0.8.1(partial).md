### Step 1: Prerequisites
sudo yum update
sudo yum install -y curl docker git make wget firewalld gnutls

TODO Install Docker version > 1.13 && < 17 
sudo yum install -y docker

```
mkdir -p /<source_root>/src/github.com/rook
export GOPATH=/<source_root>/
export PATH=$GOPATH/bin:$PATH
```

* Install `go`
```
cd  /<source_root>/src/github.com/
curl -O https://storage.googleapis.com/golang/go1.8.linux-s390x.tar.gz
tar -xvf go1.8.linux-s390x.tar.gz
mv go /usr/local
export PATH=/usr/local/go/bin:$PATH
```

* Build `Helm` 
  Refer [Helm recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Helm/7879b3689f86ddd54b5101c2cac9088fd4bc5505) to build Helm v2.6.1

* Build `dep`

```
cd /<source_root>/  
go get -d -u github.com/golang/dep  
cd $GOPATH/src/github.com/golang/dep  
git checkout v0.4.1 
go install -ldflags="-X main.version=v0.4.1" ./cmd/dep  
export PATH=$GOPATH/bin:$PATH  
dep version  
```

* Build Ceph docker image

 1. Create Dockerfile with following contents:

  ```
FROM ecos0003:5000/rhel:7.5

RUN yum install -y wget tar make git vim python-setuptools python-setuptools-devel && easy_install pip
TODO: 
COPY install-deps.sh /home/test/ceph
COPY do-cmake.sh /home/test/ceph

# Babeltrace
RUN cd /home/test && yum install -y uuid-devel glibc-devel glib2-devel popt-devel  libtool flex bison python3-sphinx automake autoconf elfutils-devel elfutils-libelf-devel libuuid-devel && \
  git clone https://github.com/efficios/babeltrace && \
  cd babeltrace && \
  git checkout v1.5.4 && \
  ./bootstrap && \
  ./configure && \
  make && \
  make install && \
  ldconfig

# userspace-rcu
RUN cd /home/test && git clone https://github.com/urcu/userspace-rcu && \
    cd userspace-rcu/ && \
    git checkout v0.10.1 && \
    ./bootstrap && \
    ./configure && \
    make && \
    make install && \
    ldconfig

# lttng-ust-dev
RUN cd /home/test && git clone https://github.com/dgoulet/lttng-ust-dev && \
   cd lttng-ust-dev/ && \
  ./bootstrap && \
  ./configure && \
  make && \
  make install && \
  ldconfig

# leveldb
RUN cd /home/test && yum install -y gcc-c++ && \
   git clone https://github.com/google/leveldb && \
   cd leveldb && \
   git checkout v1.20 && \
   make && \
   cp out-shared/libleveldb.* /usr/lib/ && \
   cp -r include/leveldb /usr/local/include/

# pecan
RUN cd /home/test && git clone https://github.com/pecan/pecan.git && \
   cd pecan/ && \
   python setup.py install

# jq
RUN cd /home/test && git clone https://github.com/stedolan/jq && \
   cd jq && \
   git checkout jq-1.5 && \
   git submodule update --init && \
   autoreconf -fi && ./configure --with-oniguruma=/usr && \
   make -j8 && make install

# Werkzeug
  pip install -U Werkzeug

RUN cd /home/test && git clone https://github.com/ceph/ceph && \
  cd ceph/ && \
  git checkout v12.2.7

ToDo: Modify install-deps.sh & do-cmake.sh

RUN ./install-deps.sh && \
  ./do_cmake.sh && \
  cd build && \
  make && \
  make install && \
  echo "Ceph 12.2.7 is installed succcessfully"

ENV PATH=/home/test/ceph/build/bin/:$PATH
ENV PYTHONPATH=/home/test/ceph/src/pybind
RUN ldconfig
  ```

  2. Build Ceph dockerfile as follows:
  ```
  docker build -t ceph_12.2.7:latest .
  ```
_*Note:* Above command will create Ceph docker image with name ceph_12.2.7:latest which will be used as base image by ceph/daemon-base image._

* Get `ceph-container` source code

```
cd /<scource_root>
git clone https://github.com/ceph/ceph-container
cd ceph-container
git checkout v3.0.7
```

* Modify following files so that it creates just daemon-base image:
  1. maint-lib/makelib.mk

```diff --git a/maint-lib/makelib.mk b/maint-lib/makelib.mk
index 203c3cd..f9fcaba 100644
--- a/maint-lib/makelib.mk
+++ b/maint-lib/makelib.mk
@@ -1,5 +1,5 @@
 # Container images built for each flavor
-IMAGES_TO_BUILD := daemon-base daemon
+IMAGES_TO_BUILD := daemon-base

 HOST_ARCH ?= $(shell uname --machine)

```

  2. maint-lib/stagelib/envglobals.py

```diff --git a/maint-lib/stagelib/envglobals.py b/maint-lib/stagelib/envglobals.py
index fcb5f41..84ad6ac 100644
--- a/maint-lib/stagelib/envglobals.py
+++ b/maint-lib/stagelib/envglobals.py
@@ -73,11 +73,11 @@ def getEnvVar(varname):


 def exportBaseImageEnvVar():
-    BASE_IMAGE = "{}:{}".format(getEnvVar('BASEOS_REPO'), getEnvVar('BASEOS_TAG'))
-    if getEnvVar('BASEOS_REGISTRY'):
-        BASE_IMAGE = "{}/{}".format(getEnvVar('BASEOS_REGISTRY'), BASE_IMAGE)
-    os.environ['BASE_IMAGE'] = BASE_IMAGE
-
+#    BASE_IMAGE = "{}:{}".format(getEnvVar('BASEOS_REPO'), getEnvVar('BASEOS_TAG'))
+#    if getEnvVar('BASEOS_REGISTRY'):
+#        BASE_IMAGE = "{}/{}".format(getEnvVar('BASEOS_REGISTRY'), BASE_IMAGE)
+#    os.environ['BASE_IMAGE'] = BASE_IMAGE
+   BASE_IMAGE = 'ceph_12.2.7:latest'
```

  3. src/daemon-base/__CEPH_BASE_PACKAGES__

  ```diff --git a/src/daemon-base/__CEPH_BASE_PACKAGES__ b/src/daemon-base/__CEPH_BASE_PACKAGES__
index 190cfd1..f4843f5 100644
--- a/src/daemon-base/__CEPH_BASE_PACKAGES__
+++ b/src/daemon-base/__CEPH_BASE_PACKAGES__
@@ -1,14 +1,5 @@
 \
         ca-certificates \
         e2fsprogs \
-        ceph-common__ENV_[CEPH_POINT_RELEASE]__  \
-        ceph-mon__ENV_[CEPH_POINT_RELEASE]__  \
-        ceph-osd__ENV_[CEPH_POINT_RELEASE]__ \
-        ceph-mds__ENV_[CEPH_POINT_RELEASE]__ \
-        rbd-mirror__ENV_[CEPH_POINT_RELEASE]__  \
-        __CEPH_MGR_PACKAGE__\
         kmod \
        lvm2 \
-        __RADOSGW_PACKAGE__ \
-        __GANESHA_PACKAGES__ \
-        __ISCSI_PACKAGES__
  ```

TODO: Gangesha, ceph-common, rbd-mirror, CEPH_MGR_PACKAGE, __RADOSGW_PACKAGE__, __ISCSI_PACKAGES__

* Build ceph-container to create ceph/daemon-base docker image
```
make FLAVORS=luminous,rhel7 build
```

_*Note:* Above command will create `ceph/daemon-base:HEAD-luminous-rhel7--s390x` docker image which will be used as Rook base image._

### Step 2: Get source code
```
cd  /<source_root>/src/github.com/rook  
git clone https://github.com/rook/rook  
cd rook  
git checkout v0.8.1  
cd $GOPATH/src/github.com/rook/rook  
```

Modify below files to add s390x support:

* Makefile

```diff --git a/Makefile b/Makefile
index b7f8c81..f960f3e 100644
--- a/Makefile
+++ b/Makefile
@@ -115,9 +115,6 @@ endif
        @$(MAKE) -C images PLATFORM=linux_$(GOHOSTARCH)

 build.all: build.common
-ifneq ($(GOHOSTARCH),amd64)
-       $(error cross platform image build only supported on amd64 host currently)
-endif
        @$(MAKE) do.build.parallel
        @$(MAKE) -C images build.all
```

* build/makelib/common.mk

```diff --git a/build/makelib/common.mk b/build/makelib/common.mk
index 152df1e..d11dc9d 100644
--- a/build/makelib/common.mk
+++ b/build/makelib/common.mk
@@ -35,7 +35,7 @@ GOHOSTOS := $(shell go env GOHOSTOS)
 GOHOSTARCH := $(shell go env GOHOSTARCH)
 HOST_PLATFORM := $(GOHOSTOS)_$(GOHOSTARCH)

-ALL_PLATFORMS ?= darwin_amd64 windows_amd64 linux_amd64 linux_arm64
+ALL_PLATFORMS ?= darwin_amd64 windows_amd64 linux_amd64 linux_arm64 linux_s390x

 ifeq ($(PLATFORM),linux_amd64)
 CROSS_TRIPLE = x86_64-linux-gnu
@@ -49,6 +49,10 @@ endif
 ifeq ($(PLATFORM),windows_amd64)
 CROSS_TRIPLE=x86_64-w64-mingw32
 endif
+ifeq ($(PLATFORM),linux_s390x)
+DEBIAN_ARCH = s390x
+CROSS_TRIPLE=s390x-redhat-linux
+endif
 export GOARM

 ifneq ($(PLATFORM),$(HOST_PLATFORM))
@@ -62,7 +66,7 @@ SED_CMD?=sed -i -e
 # set the version number. you should not need to do this
 # for the majority of scenarios.
 ifeq ($(origin VERSION), undefined)
-VERSION := $(shell git describe --dirty --always --tags | sed 's/-g/.g/g;s/-dirty/.dirty/g')
+VERSION := $(shell git describe --always --tags | sed 's/-g/.g/g;s/-dirty/.dirty/g')
 endif
 export VERSION
```

* build/makelib/golang.mk

```diff --git a/build/makelib/golang.mk b/build/makelib/golang.mk
index e41b081..3b8b2b1 100644
--- a/build/makelib/golang.mk
+++ b/build/makelib/golang.mk
@@ -177,7 +177,7 @@ $(DEP):
                GOPATH=$(TOOLS_HOST_DIR)/tmp GOBIN=$(TOOLS_HOST_DIR) $(GOHOST) get -u github.com/golang/dep/cmd/dep;\
                mv $(TOOLS_HOST_DIR)/dep $@;\
        else \
-               curl -sL -o $(DEP) https://github.com/golang/dep/releases/download/$(DEP_VERSION)/dep-$(GOHOSTOS)-$(GOHOSTARCH);\
+       cp $(GOPATH)/bin/dep $(TOOLS_HOST_DIR)/dep-v0.4.1;\
        fi
        @chmod +x $(DEP)
        @rm -fr $(TOOLS_HOST_DIR)/tmp
```

* build/makelib/helm.mk

```diff --git a/build/makelib/helm.mk b/build/makelib/helm.mk
index 607089f..e32194d 100644
--- a/build/makelib/helm.mk
+++ b/build/makelib/helm.mk
@@ -20,7 +20,7 @@ HELM_CHARTS_DIR ?= $(ROOT_DIR)/cluster/charts
 HELM_OUTPUT_DIR ?= $(OUTPUT_DIR)/charts

 HELM_HOME := $(abspath $(CACHE_DIR)/helm)
-HELM_VERSION := v2.5.1
+HELM_VERSION := v2.6.1
 HELM := $(TOOLS_HOST_DIR)/helm-$(HELM_VERSION)
 HELM_INDEX := $(HELM_OUTPUT_DIR)/index.yaml
 export HELM_HOME
@@ -31,8 +31,7 @@ $(HELM_OUTPUT_DIR):
 $(HELM):
        @echo === installing helm
        @mkdir -p $(TOOLS_HOST_DIR)/tmp
-       @curl -sL https://storage.googleapis.com/kubernetes-helm/helm-$(HELM_VERSION)-$(GOHOSTOS)-$(GOHOSTARCH).tar.gz | tar -xz -C $(TOOLS_HOST_DIR)/tmp
-       @mv $(TOOLS_HOST_DIR)/tmp/$(GOHOSTOS)-$(GOHOSTARCH)/helm $(HELM)
+       cp $(GOPATH)/src/k8s.io/helm/bin/helm $(HELM)
        @rm -fr $(TOOLS_HOST_DIR)/tmp
        @$(HELM) init -c
```

* images/ceph-toolbox/Dockerfile.base
```diff --git a/images/ceph-toolbox/Dockerfile.base b/images/ceph-toolbox/Dockerfile.base
index ed132c2..75f0e9b 100644
--- a/images/ceph-toolbox/Dockerfile.base
+++ b/images/ceph-toolbox/Dockerfile.base
@@ -17,7 +17,6 @@ FROM BASEIMAGE
 SHELL ["/bin/bash","-c"]

 RUN yum --assumeyes update && \
-    yum --assumeyes install epel-release && \
     yum --assumeyes update && \
     yum --assumeyes install \
         binutils \
```

* images/ceph-toolbox/Makefile
```diff --git a/images/ceph-toolbox/Makefile b/images/ceph-toolbox/Makefile
index 513130f..40ceb33 100644
--- a/images/ceph-toolbox/Makefile
+++ b/images/ceph-toolbox/Makefile
@@ -20,7 +20,7 @@ IMAGES = $(TOOLBOX_IMAGE) $(TOOLBOX_BASE_IMAGE)
 CACHE_IMAGES = $(TOOLBOX_BASE_IMAGE)

 CEPH_VERSION = $(shell cat ../ceph/ceph_version)
-BASEIMAGE = $(CEPH_VERSION)-$(PLATFORM_ARCH)
+BASEIMAGE = $(CEPH_VERSION)#-$(PLATFORM_ARCH)

 TEMP := $(shell mktemp -d)
```

* images/ceph/Makefile
```diff --git a/images/ceph/Makefile b/images/ceph/Makefile
index 9b3ac4d..d97da89 100755
--- a/images/ceph/Makefile
+++ b/images/ceph/Makefile
@@ -21,7 +21,7 @@ CEPH_IMAGE = $(BUILD_REGISTRY)/ceph-$(GOARCH)
 IMAGES = $(CEPH_IMAGE)

 CEPH_VERSION = $(shell cat ceph_version)
-BASEIMAGE = $(CEPH_VERSION)-$(PLATFORM_ARCH)
+BASEIMAGE = $(CEPH_VERSION)#-$(PLATFORM_ARCH)

 TEMP := $(shell mktemp -d)
```

* images/ceph/ceph_version
```diff --git a/images/ceph/ceph_version b/images/ceph/ceph_version
index 23d15c3..41e8201 100644
--- a/images/ceph/ceph_version
+++ b/images/ceph/ceph_version
@@ -1 +1 @@
-ceph/daemon-base:v3.0.7-stable-3.0-luminous-centos-7
+ceph/daemon-base:HEAD-luminous-rhel7--s390x
```

TODO: Cockroachdb build
* images/cockroachdb/Dockerfile
```diff --git a/images/cockroachdb/Dockerfile b/images/cockroachdb/Dockerfile
index bd99b08..596710f 100644
--- a/images/cockroachdb/Dockerfile
+++ b/images/cockroachdb/Dockerfile
@@ -12,7 +12,8 @@
 # See the License for the specific language governing permissions and
 # limitations under the License.

-FROM cockroachdb/cockroach:v2.0.2
+#FROM cockroachdb/cockroach:v2.0.2
+FROM ecos0003:5000/rhel:7.5

 ADD rook /usr/local/bin/
```

* images/cross/Dockerfile

```diff --git a/images/cross/Dockerfile b/images/cross/Dockerfile
index ce421a3..1cf1471 100644
--- a/images/cross/Dockerfile
+++ b/images/cross/Dockerfile
@@ -12,7 +12,8 @@
 # See the License for the specific language governing permissions and
 # limitations under the License.

-FROM ubuntu:16.04
+#FROM ubuntu:16.04
+FROM s390x/ubuntu:16.04

 # install build tools, compilers and cross compilers for all supported platforms
 RUN DEBIAN_FRONTEND=noninteractive apt-get update && \
```

* images/image.mk

```diff --git a/images/image.mk b/images/image.mk
index 579fd78..bf8af51 100644
--- a/images/image.mk
+++ b/images/image.mk
@@ -33,6 +33,9 @@ OSBASEIMAGE = $(OSBASE)
 else ifeq ($(GOARCH),arm64)
 PLATFORM_ARCH = aarch64
 OSBASEIMAGE = arm64v8/$(OSBASE)
+else ifeq ($(GOARCH),s390x)
+PLATFORM_ARCH = s390x
+OSBASEIMAGE = ecos0003:5000/rhel:7.5
 else
 $(error Unknown go architecture $(GOARCH))
 endif
```



## Testing

* tests/scripts/helm.sh
```diff --git a/tests/scripts/helm.sh b/tests/scripts/helm.sh
index 8627bbb..07bd0bc 100755
--- a/tests/scripts/helm.sh
+++ b/tests/scripts/helm.sh
@@ -7,9 +7,7 @@ install() {
     dist="$(uname -s)"
     # shellcheck disable=SC2021
     dist=$(echo "${dist}" | tr "[A-Z]" "[a-z]")
-    wget "https://storage.googleapis.com/kubernetes-helm/helm-v2.6.0-${dist}-amd64.tar.gz"
-    tar -zxvf "helm-v2.6.0-${dist}-amd64.tar.gz"
-    sudo mv "${dist}-amd64/helm" /usr/local/bin/helm
+    sudo cp ${GOPATH}/src/k8s.io/helm/bin/helm /usr/local/bin/helm

     #Init helm
     helm init
@@ -58,8 +56,8 @@ helm_reset() {
     # shellcheck disable=SC2021
     dist=$(echo "${dist}" | tr "[A-Z]" "[a-z]")
     sudo rm /usr/local/bin/helm
-    rm -rf "${dist}-amd64/"
-    rm "helm-v2.6.0-${dist}-amd64.tar.gz"*
+    rm -rf "${dist}-s390x/"
+    rm "helm-v2.6.1-${dist}-s390x.tar.gz"*
     pgrep helm | grep -v grep | awk '{print $2}'| xargs kill -9

 }
@@ -69,7 +67,7 @@ case "${1:-}" in
     up)
         install
         # shellcheck disable=2002
-        cat _output/version | xargs "${scriptdir}/makeTestImages.sh" tag amd64 || true
+        cat _output/version | xargs "${scriptdir}/makeTestImages.sh" tag s390x || true
         helm repo add stable https://kubernetes-charts.storage.googleapis.com/
         ;;
     clean)
```

* tests/scripts/makeTestImages.sh
```diff --git a/tests/scripts/makeTestImages.sh b/tests/scripts/makeTestImages.sh
index f46f634..762ce0a 100755
--- a/tests/scripts/makeTestImages.sh
+++ b/tests/scripts/makeTestImages.sh
@@ -8,7 +8,7 @@ source "${scriptdir}/../../build/common.sh"
 case "${1:-}" in
     save)
         case "${2:-}" in
-            arm|arm64|amd64)
+            arm|arm64|amd64|s390x)
                 docker tag "${BUILD_REGISTRY}/ceph-$2:latest" rook/ceph:master
                 docker tag "${BUILD_REGISTRY}/ceph-toolbox-$2:latest" rook/ceph-toolbox:master
                 docker tag "${BUILD_REGISTRY}/cockroachdb-$2:latest" rook/cockroachdb:master
@@ -30,7 +30,7 @@ case "${1:-}" in
         ;;
     load)
         case "${2:-}" in
-            arm|arm64|amd64)
+            arm|arm64|amd64|s390x)
                 docker load -i "ceph-$2.tar"
                 docker load -i "cockroachdb-$2.tar"
                 ;;
@@ -42,7 +42,7 @@ case "${1:-}" in
         ;;
     tag)
         case "${2:- }" in
-            arm|arm64|amd64)
+            arm|arm64|amd64|s390x)
                 tag_version="${3:-"master"}"
                 docker tag "${BUILD_REGISTRY}/ceph-$2:latest" "rook/ceph:${tag_version}"
                 docker tag "${BUILD_REGISTRY}/ceph-toolbox-$2:latest" "rook/ceph-toolbox:${tag_version}"
```

* tests/scripts/minikube.sh
```diff --git a/tests/scripts/minikube.sh b/tests/scripts/minikube.sh
index fe69ef8..bd0ec99 100755
--- a/tests/scripts/minikube.sh
+++ b/tests/scripts/minikube.sh
@@ -72,7 +72,7 @@ function wait_for_ssh() {
 function copy_image_to_cluster() {
     local build_image=$1
     local final_image=$2
-    docker save "${build_image}" | (eval "$(minikube docker-env --shell bash)" && docker load && docker tag "${build_image}" "${final_image}")
+    docker save "${build_image}" | (docker load && docker tag "${build_image}" "${final_image}")
 }

 # Deletes pods with 'rook-' prefix. Namespace is expected as the first argument
@@ -111,16 +111,17 @@ case "${1:-}" in
       minikube start --memory="${MEMORY}" -b localkube --kubernetes-version "${KUBE_VERSION}" --extra-config=apiserver.Authorization.Mode=RBAC
     else
       echo "starting minikube with kubeadm bootstrapper"
-      minikube start --memory="${MEMORY}" -b kubeadm --kubernetes-version "${KUBE_VERSION}"
+      minikube start --memory="${MEMORY}" --v=2 -b kubeadm --kubernetes-version "${KUBE_VERSION}" --vm-driver=none
       wait_for_ssh
     fi
     # create a link so the default dataDirHostPath will work for this environment
     minikube ssh "sudo mkdir -p /mnt/sda1/${PWD}; sudo mkdir -p $(dirname $PWD); sudo ln -s /mnt/sda1/${PWD} $(dirname $PWD)/"
     minikube ssh "sudo mkdir /mnt/sda1/var/lib/rook;sudo ln -s /mnt/sda1/var/lib/rook /var/lib/rook"
-    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-amd64" rook/ceph:master
-    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-toolbox-amd64" rook/ceph-toolbox:master
-    copy_image_to_cluster "${BUILD_REGISTRY}/cockroachdb-amd64" rook/cockroachdb:master
-    copy_image_to_cluster "${BUILD_REGISTRY}/minio-amd64" rook/minio:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-s390x" rook/ceph:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-toolbox-s390x" rook/ceph-toolbox:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/cockroachdb-s390x" rook/cockroachdb:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/minio-s390x" rook/minio:master
+
     ;;
   down)
     minikube stop
@@ -131,10 +132,11 @@ case "${1:-}" in
     ;;
   update)
     echo "updating the rook images"
-    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-amd64" rook/ceph:master
-    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-toolbox-amd64" rook/ceph-toolbox:master
-    copy_image_to_cluster "${BUILD_REGISTRY}/cockroachdb-amd64" rook/cockroachdb:master
-    copy_image_to_cluster "${BUILD_REGISTRY}/minio-amd64" rook/minio:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-s390x" rook/ceph:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-toolbox-s390x" rook/ceph-toolbox:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/cockroachdb-s390x" rook/cockroachdb:master
+    copy_image_to_cluster "${BUILD_REGISTRY}/minio-s390x" rook/minio:master
+
     ;;
   restart)
     if check_context; then
@@ -155,8 +157,8 @@ case "${1:-}" in
   helm)
     echo " copying rook image for helm"
     helm_tag="$(cat _output/version)"
-    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-amd64" "rook/ceph:${helm_tag}"
-    copy_image_to_cluster "${BUILD_REGISTRY}/minio-amd64" "rook/minio:${helm_tag}"
+    copy_image_to_cluster "${BUILD_REGISTRY}/ceph-s390x" "rook/ceph:${helm_tag}"
+    copy_image_to_cluster "${BUILD_REGISTRY}/minio-s390x" "rook/minio:${helm_tag}"
     ;;
   clean)
     minikube delete
```


============================== 0.7.1 ============================== 

* Edit `build/makelib/helm.mk`

```diff --git a/build/makelib/helm.mk b/build/makelib/helm.mk  
index e0e2706..d5ed7e2 100644
--- a/build/makelib/helm.mk
+++ b/build/makelib/helm.mk
@@ -31,8 +31,7 @@ $(HELM_OUTPUT_DIR):
$(HELM):
        @echo === installing helm
        @mkdir -p $(TOOLS_HOST_DIR)/tmp
-       @curl -sL https://storage.googleapis.com/kubernetes-helm/helm-$(HELM_VERSION)-$(GOHOSTOS)-$(GOHOSTARCH).tar.gz | tar -xz -C $(TOOLS_HOST_DIR)/tmp
-       @mv $(TOOLS_HOST_DIR)/tmp/$(GOHOSTOS)-$(GOHOSTARCH)/helm $(HELM)
+       @cp $(GOPATH)/src/k8s.io/helm/bin/helm $(HELM)
        @rm -fr $(TOOLS_HOST_DIR)/tmp
        @$(HELM) init -c
```

#Edit golang.mk for dep binary
```diff --git a/build/makelib/golang.mk b/build/makelib/golang.mk
index ff31168..3caeb57 100644
--- a/build/makelib/golang.mk
+++ b/build/makelib/golang.mk
@@ -173,7 +173,8 @@ go.vendor: $(DEP)
$(DEP):
        @echo === installing dep
        @mkdir -p $(TOOLS_HOST_DIR)
-       @curl -sL -o $(DEP) https://github.com/golang/dep/releases/download/$(DEP_VERSION)/dep-$(GOHOSTOS)-$(GOHOSTARCH)
+       #@curl -sL -o $(DEP) https://github.com/golang/dep/releases/download/$(DEP_VERSION)/dep-$(GOHOSTOS)-$(GOHOSTARCH)
+       @cp $(GOPATH)/bin/dep $(TOOLS_HOST_DIR)/dep-v0.3.2
        @chmod +x $(DEP)

$(GOLINT):
```

#### make changes to build/makelib/common.mk
#### Edit build/makelib/common.mk to remove --dirty flag from git describe
```diff
--- a/build/makelib/common.mk
+++ b/build/makelib/common.mk
@@ -35,7 +35,7 @@ GOHOSTOS := $(shell go env GOHOSTOS)
GOHOSTARCH := $(shell go env GOHOSTARCH)
HOST_PLATFORM := $(GOHOSTOS)_$(GOHOSTARCH)

-ALL_PLATFORMS ?= darwin_amd64 windows_amd64 linux_amd64 linux_arm64
+ALL_PLATFORMS ?= darwin_amd64 windows_amd64 linux_amd64 linux_arm64 linux_s390x

ifeq ($(PLATFORM),linux_amd64)
CROSS_TRIPLE = x86_64-linux-gnu
@@ -51,6 +51,9 @@ endif
ifeq ($(PLATFORM),windows_amd64)
CROSS_TRIPLE=x86_64-w64-mingw32
endif
+ifeq ($(PLATFORM),linux_s390x)
+DEBIAN_ARCH = s390x
+endif
export GOARM

ifneq ($(PLATFORM),$(HOST_PLATFORM))
@@ -64,7 +67,7 @@ SED_CMD?=sed -i -e
# set the version number. you should not need to do this
# for the majority of scenarios.
ifeq ($(origin VERSION), undefined)
-VERSION := $(shell git describe --dirty --always --tags | sed 's/-g/.g/g;s/-dirty/.dirty/g')
+VERSION := $(shell git describe --always --tags | sed 's/-g/.g/g;s/-dirty/.dirty/g')
endif
export VERSION
```
#### images/image.mk to remove platform check

```diff --git a/images/image.mk b/images/image.mk
index b6618e3..f82df04 100644
--- a/images/image.mk
+++ b/images/image.mk
@@ -21,19 +21,26 @@ override GOOS=linux
SELF_DIR := $(dir $(lastword $(MAKEFILE_LIST)))
include $(SELF_DIR)/../build/makelib/common.mk

-ifneq ($(GOHOSTARCH),amd64)
-$(error image build only supported on amd64 host currently)
-endif
+#ifneq ($(GOHOSTARCH),amd64)
+#$(error image build only supported on amd64 host currently)
+#endif

# the registry used for cached images
CACHE_REGISTRY := cache

# the base ubuntu image to use
+ifeq ($(GOARCH),s390x)
+OSBASE ?= s390x/ubuntu:16.04
+else
OSBASE ?= ubuntu:xenial
+endif

ifeq ($(GOARCH),amd64)
OSBASEIMAGE=$(OSBASE)
endif
+ifeq ($(GOARCH),s390x)
+OSBASEIMAGE=$(OSBASE)
+endif
ifeq ($(GOARCH),arm)
OSBASEIMAGE=arm32v7/$(OSBASE)
endif
```

#### Edit images/Makefile
```diff --git a/images/Makefile b/images/Makefile
index e3a9dfd..75cabad 100644
--- a/images/Makefile
+++ b/images/Makefile
@@ -14,7 +14,7 @@

include image.mk

-PLATFORMS ?= linux_amd64 linux_arm64
+PLATFORMS ?= linux_amd64 linux_arm64 linux_s390x

# ====================================================================================
# Image Targets

#### Edit Makefile file to replace amd64 with s390x
diff --git a/Makefile b/Makefile
index cf1b267..8b244cf 100644
--- a/Makefile
+++ b/Makefile
@@ -113,9 +113,9 @@ build: build.common
        @$(MAKE) go.build
# if building on non-linux platforms, also build the linux container
ifneq ($(GOOS),linux)
-       @$(MAKE) go.build PLATFORM=linux_amd64
+       @$(MAKE) go.build PLATFORM=linux_s390x
endif
-       @$(MAKE) -C images PLATFORM=linux_amd64
+       @$(MAKE) -C images PLATFORM=linux_s390x

build.all: build.common
        @$(MAKE) do.build.parallel
```

#### Edit DockerFile
```diff --git a/images/rook/Dockerfile.base b/images/rook/Dockerfile.base
index cfde7d5..6d3391a 100644
--- a/images/rook/Dockerfile.base
+++ b/images/rook/Dockerfile.base
@@ -23,13 +23,13 @@ RUN CEPH_VERSION=luminous && \
     DEBIAN_FRONTEND=noninteractive apt-get install -yy -q --no-install-recommends \
         ca-certificates \
         ceph-common \
-        ceph-mon \
-        ceph-osd \
-        ceph-mds \
-        ceph-mgr \
+        #ceph-mon \
+        #ceph-osd \
+        #ceph-mds \
+        #ceph-mgr \
         kmod \
-        radosgw \
-        rbd-mirror && \
+        radosgw && \
+        #rbd-mirror && \
     DEBIAN_FRONTEND=noninteractive apt-get upgrade -y && \
     DEBIAN_FRONTEND=noninteractive apt-get autoremove -y && \
     DEBIAN_FRONTEND=noninteractive apt-get clean && \

```

#### build rook
make
# Ceph part

# kubectl part
curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/v1.10.0/bin/linux/s390x/kubectl
chmod +x kubectl 
sudo mv kubectl /usr/local/bin/

#### Test Framework  

1. Setup Miniube  
Installed golang-1.9  
git clone https://github.com/kubernetes/minikube.git $GOPATH/src/k8s.io/minikube  
cd $GOPATH/src/k8s.io/minikube   
git checkout v0.26.1  

2. Edit tests/scripts/minikube.sh 
  
```diff
@@ -13,7 +13,7 @@ EOF
    
@@ -13,7 +13,7 @@ EOF
     minikube ssh "sudo chown root:root ˜/rook"
     minikube ssh "sudo mkdir -p /usr/libexec/kubernetes/kubelet-plugins/volume/exec/rook.io˜rook"
     minikube ssh "sudo mv ˜/rook /usr/libexec/kubernetes/kubelet-plugins/volume/exec/rook.io˜rook"
-    minikube start --memory=${MEMORY}  --kubernetes-version ${KUBE_VERSION} --extra-config=apiserver.Authorization.Mode=RBAC
+    minikube start --memory=${MEMORY}  --kubernetes-version ${KUBE_VERSION} --vm-driver=none  --extra-config=apiserver.Authorization.Mode=RBAC
}

# workaround for kube-dns CrashLoopBackOff issue with RBAC enabled
@@ -70,7 +70,7 @@ function wait_for_ssh() {
function copy_image_to_cluster() {
     local build_image=$1
     local final_image=$2
-    docker save ${build_image} | (eval $(minikube docker-env) && docker load && docker tag ${build_image} ${final_image})
+    docker save ${build_image} | (docker load && docker tag ${build_image} ${final_image})
}

# Deletes pods with 'rook-' prefix. Namespace is expected as the first argument
@@ -95,27 +95,27 @@ MEMORY=${MEMORY:-"3000"}
# IP for kubelet to use. This is the default IP when using the virtualbox driver.
# Using kubeadm bootstrapper, kubelet uses the internal host IP to be used when using NodePort service, which will prevent tests being run
# outside the host access to any exposed services via NodePort.
-NODE_IP=${NODE_IP:-"192.168.99.100"}
+NODE_IP=${NODE_IP:-"9.47.69.130"}

case "${1:-}" in
   up)
     # Use kubeadm bootstrapper for 1.9+ since localkube was deprecated in 1.8
     if [[ $KUBE_VERSION == v1.5* ]] || [[ $KUBE_VERSION == v1.6* ]] || [[ $KUBE_VERSION == v1.7* ]] ; then
       echo "starting minikube with localkube bootstrapper"
-      minikube start --memory=${MEMORY} --kubernetes-version ${KUBE_VERSION} --extra-config=apiserver.Authorization.Mode=RBAC
+      minikube start --memory=${MEMORY} --kubernetes-version ${KUBE_VERSION} --vm-driver=none --extra-config=apiserver.Authorization.Mode=RBAC
       wait_for_ssh
       enable_roles_for_RBAC
       echo "initializing flexvolume for rook"
       init_flexvolume
     else
       echo "starting minikube with kubeadm bootstrapper"
-      minikube start --memory=${MEMORY} -b kubeadm --kubernetes-version ${KUBE_VERSION} --extra-config=kubelet.node-ip=${NODE_IP}
+      minikube start --memory=${MEMORY} -b kubeadm  --vm-driver=none --extra-config=kubelet.node-ip=${NODE_IP}
       wait_for_ssh
     fi
     # create a link so the default dataDirHostPath will work for this environment
     minikube ssh "sudo mkdir /mnt/sda1/var/lib/rook;sudo ln -s /mnt/sda1/var/lib/rook /var/lib/rook"
-    copy_image_to_cluster ${BUILD_REGISTRY}/rook-amd64 rook/rook:master
-    copy_image_to_cluster ${BUILD_REGISTRY}/toolbox-amd64 rook/toolbox:master
+    copy_image_to_cluster ${BUILD_REGISTRY}/rook-s390x rook/rook:master
+    copy_image_to_cluster ${BUILD_REGISTRY}/toolbox-s390x rook/toolbox:master
     ;;
   down)
     minikube stop
@@ -126,8 +126,8 @@ case "${1:-}" in
     ;;
   update)
     echo "updating the rook images"
-    copy_image_to_cluster ${BUILD_REGISTRY}/rook-amd64 rook/rook:master
-    copy_image_to_cluster ${BUILD_REGISTRY}/toolbox-amd64 rook/toolbox:master
+    copy_image_to_cluster ${BUILD_REGISTRY}/rook-s390x rook/rook:master
+    copy_image_to_cluster ${BUILD_REGISTRY}/toolbox-s390x rook/toolbox:master
     ;;
   restart)
     if check_context; then
@@ -148,7 +148,7 @@ case "${1:-}" in
   helm)
     echo " copying rook image for helm"
     helm_tag="`cat _output/version`"
-    copy_image_to_cluster ${BUILD_REGISTRY}/rook-amd64 rook/rook:${helm_tag}
+    copy_image_to_cluster ${BUILD_REGISTRY}/rook-s390x rook/rook:${helm_tag}
     ;;
   clean)
     minikube delete

```
3. tests/scripts/minikube.sh up
4. tests/scripts/minikube.sh helm
5. Edit helm.sh  

```diff
--- a/tests/scripts/helm.sh
+++ b/tests/scripts/helm.sh
@@ -5,9 +5,9 @@ install() {
     #Download and unpack helm
     local dist=`uname -s`
     dist=`echo ${dist} | tr "[A-Z]" "[a-z]"`
-    wget https://storage.googleapis.com/kubernetes-helm/helm-v2.6.0-${dist}-amd64.tar.gz
-    tar -zxvf helm-v2.6.0-${dist}-amd64.tar.gz
-    sudo mv ${dist}-amd64/helm /usr/local/bin/helm
+    sudo cp ${GOPATH}/src/k8s.io/helm/bin/helm /usr/local/bin/helm

     #Init helm
     helm init
@@ -64,7 +64,7 @@ helm_reset() {
case "${1:-}" in
   up)
     install
-    cat _output/version | xargs ${scriptdir}/makeTestImages.sh tag amd64 || true
+    cat _output/version | xargs ${scriptdir}/makeTestImages.sh tag s390x || true
     helm repo add stable https://kubernetes-charts.storage.googleapis.com/
     ;;
   clean)
```

6. tests/scripts/helm.sh up
7. _output/tests/linux_s390x/integration  -test.v |& tee test_log_1


if docker images on host gettibng deleted, try setting minikube_home var