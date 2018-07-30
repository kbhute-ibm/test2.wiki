#### Run as root user

apt-get update
apt-get install -y curl docker git make wget firewalld gnutls-bin

#### Install Docker version 1.13.1
#### For now copy docker binary  1.13.1 from /scratch/ecos0013/chandranana/Docker1.13/

mkdir -p /<source_root>/src/github.com/rook

#### installing go 1.8
cd  /<source_root>/src/github.com/
curl -O https://storage.googleapis.com/golang/go1.8.linux-s390x.tar.gz
tar -xvf go1.8.linux-s390x.tar.gz
mv go /usr/local

export PATH=/usr/local/go/bin:$PATH
export GOPATH=/<source_root>/

#### build helm v2.5.1 - refer recipe for v2.6.1 build

https://github.com/linux-on-ibm-z/docs/wiki/Building-Helm/7879b3689f86ddd54b5101c2cac9088fd4bc5505   
cd  /<source_root>/src/github.com/  

#### building dep - https://github.com/golang/dep/blob/master/docs/installation.md  
cd /<source_root>/  
go get -d -u github.com/golang/dep  
cd $GOPATH/src/github.com/golang/dep  
git checkout v0.3.2  
go install -ldflags="-X main.version=v0.3.2" ./cmd/dep  
export PATH=$GOPATH/bin:$PATH  
dep version  

#### download source  
cd  /<source_root>/src/github.com/rook  
git clone https://github.com/rook/rook  
cd rook  
git checkout v0.7.1  
cd $GOPATH/src/github.com/rook/rook  

#### Edit helm related make file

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

#### Create a container using rook-base-s390x image(generated after running make command) & build ceph binaries in it 
```
docker images
docker run --name rook_update -it build-94774163/rook-base-s390x:latest
##Build ceph (https://clm-app.persistent.co.in:9443/ccm/web/projects/LoZ_CM#action=com.ibm.team.workitem.viewWorkItem&id=51060) in this container & Copy built binaries to /usr/bin
cd /home
cp /home/ceph/build/bin/* /usr/bin/
export PATH=/usr/bin:$PATH
export PYTHONPATH=/home/ceph/src/pybind
ldconfig
exit
```
#### commit the changes, create image of the container and replace rook-base-s390x image with this image  
docker commit rook_update build-94774163/rook-base-s390x:new  
docker tag build-94774163/rook-base-s390x:latest build-94774163/rook-base-s390x:old  
docker tag build-94774163/rook-base-s390x:new build-94774163/rook-base-s390x:latest  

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