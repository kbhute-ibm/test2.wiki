```diff
diff --git a/ceph-releases/ALL/centos/daemon-base/__DOCKERFILE_INSTALL__ b/ceph-releases/ALL/centos/daemon-base/__DOCKERFILE_INSTALL__
index 8efd56d..fdfc415 100644
--- a/ceph-releases/ALL/centos/daemon-base/__DOCKERFILE_INSTALL__
+++ b/ceph-releases/ALL/centos/daemon-base/__DOCKERFILE_INSTALL__
@@ -11,8 +11,8 @@ bash -c ' \
       curl -L https://shaman.ceph.com/api/repos/$repo/master/latest/__ENV_[BASEOS_REPO]__/__ENV_[BASEOS_TAG]__/repo > /etc/yum.repos.d/$repo.repo ; \
     done ; \
   fi' && \
-yum update -y && \
+/opt/ibm-yum.sh update -y && \
 rpm --import 'https://download.ceph.com/keys/release.asc' && \
 rpm -Uvh http://download.ceph.com/rpm-${CEPH_VERSION}/el7/noarch/ceph-release-1-1.el7.noarch.rpm && \
-yum install -y epel-release && \
-yum install -y __CEPH_BASE_PACKAGES__
+
+/opt/ibm-yum.sh install -y __CEPH_BASE_PACKAGES__
```

```diff
diff --git a/ceph-releases/ALL/rhel7/daemon-base/__DOCKERFILE_INSTALL__ b/ceph-releases/ALL/rhel7/daemon-base/__DOCKERFILE_INSTALL__
index c5836a0..0c8825a 100644
--- a/ceph-releases/ALL/rhel7/daemon-base/__DOCKERFILE_INSTALL__
+++ b/ceph-releases/ALL/rhel7/daemon-base/__DOCKERFILE_INSTALL__
@@ -1,3 +1,3 @@
-yum update -y && \
-yum install -y wget unzip util-linux python-setuptools udev device-mapper && \
-yum install -y __CEPH_BASE_PACKAGES__
+/opt/ibm-yum.sh update -y && \
+/opt/ibm-yum.sh install -y wget unzip util-linux python-setuptools udev device-mapper && \
+/opt/ibm-yum.sh install -y __CEPH_BASE_PACKAGES__
```

```diff
diff --git a/maint-lib/makelib.mk b/maint-lib/makelib.mk
index 3f5057a..6106985 100644
--- a/maint-lib/makelib.mk
+++ b/maint-lib/makelib.mk
@@ -1,5 +1,5 @@
 # Container images built for each flavor
-IMAGES_TO_BUILD := daemon-base daemon
+IMAGES_TO_BUILD := daemon-base
 
 HOST_ARCH ?= $(shell uname --machine)
 
@@ -14,7 +14,7 @@ define set_env_vars
 $(shell bash -c 'set -eu ; \
 	function set_var () { export $$1="$$2" ; echo -n $$1="\"$$2\" " ; } ; \
 	function val_or_default () { if [ -n "$$1" ]; then echo "$$1" ; else echo "$$2" ; fi ; } ; \
	set_var HOST_ARCH          "$(word 1, $(subst $(comma), ,$(1)))" ; \
 	ceph_version_spec="$(word 2, $(subst $(comma), ,$(1)))" ; \
 	set_var CEPH_VERSION       "$$(bash maint-lib/ceph_version.sh "$$ceph_version_spec" CEPH_VERSION)" ; \
 	set_var CEPH_POINT_RELEASE "$$(bash maint-lib/ceph_version.sh "$$ceph_version_spec" CEPH_POINT_RELEASE)" ; \
```

```diff
diff --git a/src/daemon-base/Dockerfile b/src/daemon-base/Dockerfile
index 2e496ed..51dfec1 100644
--- a/src/daemon-base/Dockerfile
+++ b/src/daemon-base/Dockerfile
@@ -1,6 +1,7 @@
 # CEPH DAEMON BASE IMAGE
 
-FROM __ENV_[BASE_IMAGE]__
+#FROM __ENV_[BASE_IMAGE]__
+FROM ecos0003:5000/rhel:7.5
 MAINTAINER __DOCKERFILE_MAINTAINER__
 
 __DOCKERFILE_TRACEABILITY_LABELS__
@@ -41,3 +42,5 @@ RUN \
     #
     # Verify that the packages installed haven't been accidentally cleaned
     __DOCKERFILE_VERIFY_PACKAGES__
+
+__INSTALL_CEPH_MANUALLY__
```

```diff
diff --git a/src/daemon-base/__CEPH_BASE_PACKAGES__ b/src/daemon-base/__CEPH_BASE_PACKAGES__
index 190cfd1..f8e6d1a 100644
--- a/src/daemon-base/__CEPH_BASE_PACKAGES__
+++ b/src/daemon-base/__CEPH_BASE_PACKAGES__
@@ -2,13 +2,5 @@
         ca-certificates \
         e2fsprogs \
         ceph-common__ENV_[CEPH_POINT_RELEASE]__  \
-        ceph-mon__ENV_[CEPH_POINT_RELEASE]__  \
-        ceph-osd__ENV_[CEPH_POINT_RELEASE]__ \
-        ceph-mds__ENV_[CEPH_POINT_RELEASE]__ \
-        rbd-mirror__ENV_[CEPH_POINT_RELEASE]__  \
-        __CEPH_MGR_PACKAGE__\
         kmod \
-        lvm2 \
-        __RADOSGW_PACKAGE__ \
-        __GANESHA_PACKAGES__ \
-        __ISCSI_PACKAGES__
+        lvm2
```

__INSTALL_CEPH_MANUALLY__
```
RUN /opt/ibm-yum.sh install -y wget tar make git vim python-setuptools python-setuptools-devel && easy_install pip

# Babeltrace
RUN cd /home/test && /opt/ibm-yum.sh install -y uuid-devel glibc-devel glib2-devel popt-devel  libtool flex bison python3-sphinx automake autoconf elfutils-devel elfutils-libelf-devel libuuid-devel && git clone https://github.com/efficios/babeltrace && \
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
RUN cd /home/test && /opt/ibm-yum.sh install -y gcc-c++ && git clone https://github.com/google/leveldb && \
   cd leveldb && \
   git checkout v1.20 && \
   make && \
   cp out-shared/libleveldb.* /usr/lib/ && \
   cp -r include/leveldb /usr/local/include/

RUN cd /home/test && git clone https://github.com/ceph/ceph && \
  cd ceph/ && \
  git checkout v12.2.5

RUN rm /home/test/ceph/ceph.spec.in /home/test/ceph/install-deps.sh /home/test/ceph/run-make-check.sh

ADD ceph.spec.in /home/test/ceph/
ADD install-deps.sh /home/test/ceph/

RUN cd /home/test/ceph/ && \
  ./install-deps.sh

RUN cd /home/test/ceph/ && \
  ./do_cmake.sh && \
  cd build && \
  make && \
  make install && \
  echo "Ceph 12.2.5 is installed succcessfully"
