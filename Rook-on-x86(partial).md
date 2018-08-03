
#### Run as root user  
  apt-get update  
  apt-get install -y curl git make  wget




#### Install docker 1.13.1


apt-get install-y libltdl7  
wget https://apt.dockerproject.org/repo/pool/main/d/docker-engine/docker-engine_1.13.1-0˜ubuntu-xenial_amd64.deb  
dpkg -i docker-engine_1.13.1-0˜ubuntu-xenial_amd64.deb  
service docker start

#### install go v 1.8


curl -O https://storage.googleapis.com/golang/go1.8.linux-amd64.tar.gz  
tar -xvf go1.8.linux-amd64.tar.gz  
mv go /usr/local  

#### Set Environment variables  
export PATH=/usr/local/go/bin:$PATH  
export GOPATH=/<source_root>/  

#### download rook source  
mkdir -p $GOPATH/src/github.com/rook  
cd  /<source_root>/src/github.com/rook  
git clone https://github.com/rook/rook  
cd rook  
git checkout v0.7.1  
make  
 
#### install minikube  
curl -o minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64  
chmod +x minikube  
mv minikube /usr/local/bin/  
curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com  /kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl && chmod +x kubectl  
mv kubectl /usr/local/bin/  
export MINIKUBE_WANTUPDATENOTIFICATION=false  
export MINIKUBE_WANTREPORTERRORPROMPT=false  
export MINIKUBE_HOME=$HOME  
export CHANGE_MINIKUBE_NONE_USER=true  
mkdir $HOME/.kube || true  
touch $HOME/.kube/config  
export KUBECONFIG=$HOME/.kube/config  
systemctl start docker.service


#### Running tests:  
##### Edit the minikube.sh 
 
```diff
--- a/tests/scripts/minikube.sh  
+++ b/tests/scripts/minikube.sh  
@@ -13,7 +13,7 @@ EOF
     minikube ssh "sudo chown root:root ˜/rook"
     minikube ssh "sudo mkdir -p /usr/libexec/kubernetes/kubelet-plugins/volume/exec/rook.io˜rook"
     minikube ssh "sudo mv ˜/rook /usr/libexec/kubernetes/kubelet-plugins/volume/exec/rook.io˜rook"
-    minikube start --memory=${MEMORY}  --kubernetes-version ${KUBE_VERSION} --extra-config=apiserver.Authorization.Mode=RBAC
+    minikube start --memory=${MEMORY}  --kubernetes-version ${KUBE_VERSION} --vm-driver=none --extra-config=apiserver.Authorization.Mode=RBAC
}
```

#### workaround for kube-dns CrashLoopBackOff issue with RBAC enabled  
```diff
@@ -70,7 +70,7 @@ function wait_for_ssh() {
function copy_image_to_cluster() {
     local build_image=$1
     local final_image=$2
-    docker save ${build_image} | (eval $(minikube docker-env) && docker load && docker tag ${build_image} ${final_image})
+    docker save ${build_image} | (docker load && docker tag ${build_image} ${final_image})
}
```

#### Deletes pods with 'rook-' prefix. Namespace is expected as the first argument  

```diff
@@ -102,14 +102,14 @@ case "${1:-}" in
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
+      minikube start --memory=${MEMORY} -b kubeadm --kubernetes-version ${KUBE_VERSION} --vm-driver=none --extra-config=kubelet.node-ip=${NODE_IP}
       wait_for_ssh
     fi
```
 ####  create a link so the default dataDirHostPath will work for this environment


#### Run test scripts to start minikube  
tests/scripts/minikube.sh up  
tests/scripts/minikube.sh helm  
tests/scripts/helm.sh up  
unset GOROOT  

#### Execute tests  
go test -v -timeout 1800s ./tests/integration  
OR  
#### To run unit tests  
make test  

helm -> needs helm restart or helm init --upgrade