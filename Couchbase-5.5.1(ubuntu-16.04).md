# Building Couchbase

The instructions provided below specify the steps to build Couchbase version 5.5.1 on Linux on IBM Z for following distributions:

* Ubuntu (16.04)

_**General Notes:**_  

* _When following the steps below please use standard permissions user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Step 1 : Install the Dependencies

*   Ubuntu 16.04 
  
		sudo apt-get update && sudo apt-get install -y autoconf automake check cmake curl flex gcc-4.8 git g++-4.8 libcurl4-openssl-dev libevent-dev libglib2.0-dev libncurses5-dev libsnappy-dev libssl-dev libtool libxml2-utils make openssl pkg-config python python-dev ruby sqlite3 subversion tar unixodbc unixodbc-dev vim wget xsltproc golang-1.9 xinetd
		sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 1
 		sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 1  
		export PATH=/usr/lib/go-1.9/bin:$PATH  
       
*	Install Java 
 		
		cd /<source_root>/
	    Download the Java SDK 8 Installable package for Linux on z Systems 64-bit from [here](https://developer.ibm.com/javasdk/downloads/#tab_sdk8) and use the command below to install java  
		
 	    chmod +x ibm-java-s390x-sdk-8.0-5.17.bin 
		sudo ./ibm-java-s390x-sdk-8.0-5.17.bin	
		export JAVA_HOME=<path_to_java_installation_directory>
		export PATH=$JAVA_HOME/bin:$PATH  
		

**Other dependencies**
	
*	json    

	```bash
	cd /<source_root>/
	git clone https://github.com/nlohmann/json
	cd json
	export PATH=$PATH:`pwd`
 	```
 	
  *	Boost 1.66.0  
  
	```bash
	cd /<source_root>/
	wget https://dl.bintray.com/boostorg/release/1.66.0/source/boost_1_66_0.tar.gz
	tar -xvzf boost_1_66_0.tar.gz 
	sudo ln -s <source_root>/boost_1_66_0/boost /usr/include/boost
 	```

*	Erlang couchbase-watson  
   
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/erlang.git
	cd erlang && git checkout couchbase-watson
	./otp_build autoconf
	touch lib/debugger/SKIP lib/megaco/SKIP lib/observer/SKIP lib/wx/SKIP
	./configure --prefix=/usr/local --enable-smp-support --disable-hipe --disable-fp-exceptions CFLAGS="-fno-strict-aliasing -O3 -ggdb3 -DOPENSSL_NO_EC=1"
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) && sudo make install
	```	 
  
*	Flatbuffers  
    	
	* Download the source code
		
	```bash
	cd /<source_root>/
	git clone https://github.com/google/flatbuffers
	cd flatbuffers && git checkout v1.5.0
	```
    	
	* Edit the file `include/flatbuffers/flatbuffers.h`

	```diff
	@@ -69,6 +69,7 @@
 
 	// The wire format uses a little endian encoding (since that's efficient for
 	// the common platforms).
	+#define FLATBUFFERS_LITTLEENDIAN 0
 	#if !defined(FLATBUFFERS_LITTLEENDIAN)
   	#if defined(__GNUC__) || defined(__clang__)
	#ifdef __BIG_ENDIAN__
	```

	* Install Flatbuffers 
	
	```bash
	cmake -G "Unix Makefiles"
	make && export PATH=$PATH:`pwd`
	sudo make install
	```
  
*	ICU 54.1  
  
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/icu4c.git
	cd icu4c/source && git checkout r54.1
	./configure --prefix=/usr/local --disable-extras --disable-layout --disable-tests --disable-samples
	make && sudo make install
	```
    
*	Jemalloc 4.3.1  
   
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/jemalloc.git
	cd jemalloc && git checkout 4.3.1
	autoconf configure.ac > configure
	chmod u+x configure
	CPPFLAGS=-I/usr/local/include ./configure --prefix=/usr/local --with-jemalloc-prefix=je_ --disable-cache-oblivious --disable-zone-allocator --enable-prof
	make build_lib_shared
	sudo make install_lib_shared install_include
	```
  
*	To install V8 5.9-couchbase libraries, follow the steps given below:
   
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/v8.git
	cd v8 && git checkout 5.9-couchbase
	```
	          
*	Follow the steps given below:
	```bash
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) s390x.release GYPFLAGS+="-Dcomponent=shared_library -Dv8_enable_backtrace=1 -Dv8_use_snapshot='true' -Dclang=0 -Dv8_use_external_startup_data=0 -Dv8_enable_i18n_support=0 -Dtest_isolation_mode=noop" PYTHONPATH=`pwd`/third_party/argparse-1.4.0 (For Ubuntu only)

	sudo cp -vR include/* /usr/local/include/
	sudo chmod 644 /usr/local/include/libplatform/libplatform.h
	sudo chmod 644 /usr/local/include/v8*h
	sudo cp -v out/s390x.release/lib.target/libv8.so /usr/local/lib/
	sudo cp -v out/s390x.release/lib.target/libv8_libbase.so /usr/local/lib/
	sudo cp -v /home/test/v8/out/s390x.release/lib.target/libv8_libplatform.so /usr/local/lib/
	sudo chmod -f 755 /usr/local/lib/libv8.so
	```
		
#### Step 2 : Download the Repo tool

*	Download the Repo tool using cURL tool and ensure that it has execute permissions
        
	```bash
	cd /<source_root>/
	curl https://storage.googleapis.com/git-repo-downloads/repo > repo
	chmod a+x repo
	```	
            
#### Step 3 : Build, install and test Couchbase

*	Create a directory couchbase

	```bash
	mkdir -p /<source_root>/couchbase
	```
		
*	Clone the Couchbase 5.5.1 release using the the manifest file via Repo tool with the _init_ and _sync_ commands
	
	```bash
	cd /<source_root>/couchbase
	git config --global user.email your@email.addr
	git config --global user.name  your_name
	../repo init -u git://github.com/couchbase/manifest -m released/5.5.1.xml
	../repo sync
	```
		
*	Edit the following files
   

 	1. `/<source_root>/couchbase/forestdb/src/arch.h`
	
 		```diff
		@@ -316,6 +316,10 @@
       	#define spin_unlock(arg) pthread_spin_unlock(arg)
       	#define spin_destroy(arg) pthread_spin_destroy(arg)
       	#define SPIN_INITIALIZER (spin_t)(1)
		+     #if defined(__s390x__)
		+        #undef SPIN_INITIALIZER
		+        #define SPIN_INITIALIZER (spin_t)(0)
		+     #endif
     	#endif
     	#ifndef mutex_t
       	// mutex
 		```
			             
	2.  `/<source_root>/couchbase/forestdb/utils/debug.cc`

 		```diff
		@@ -89,6 +89,8 @@ static void sigsegv_handler(int sig, siginfo_t *siginfo, void *context)
     	ucontext *u = (ucontext *)context;
 		#ifdef REG_RIP // Test if the Program Counter is 64 bits
     		unsigned char *pc = (unsigned char *)u->uc_mcontext.gregs[REG_RIP];
		+ #elif __s390x__
		+    unsigned char *pc = (unsigned char *)u->uc_mcontext.psw.addr;
 		#else // 32 bit machine, PC is stored in %eip register
     		unsigned char *pc = (unsigned char *)u->uc_mcontext.gregs[REG_EIP];
 		#endif // REG_RIP for 64-bit machines
 		```	
 		
	3. `/<source_root>/couchbase/platform/CMakeLists.txt`

	 	```diff
	 	@@ -165,7 +165,6 @@ ADD_LIBRARY(platform_so SHARED ${PLATFORM_FILES}
                             src/cbassert.c
                             src/checked_snprintf.cc
                             src/crc32c.cc
		- 		     src/crc32c_sse4_2.cc
                             src/crc32c_private.h
                             src/global_new_replacement.cc
                             src/processclock.cc
 	 	```

	4. `/<source_root>/couchbase/platform/include/platform/crc32c.h`
 
 		```diff
		@@ -39,7 +39,7 @@
		 // To fix will require refactoring to hide the X86 dependencies when
		 // built on another platform.
		 //
		-#if !defined(__x86_64__) && !defined(_M_X64) && !defined(_M_IX86)
		+#if !defined(__x86_64__) && !defined(_M_X64) && !defined(_M_IX86) && !defined(__s390x__)
		 #error "crc32c requires X86 SSE4.2 for hardware acceleration"
		 #endif
 		```

	5. `/<source_root>/couchbase/platform/src/crc32c.cc `

	 	```diff
		@@ -52,6 +52,7 @@
		 //
 
		 #include "platform/crc32c.h"
		+#include <crc32-s390x.h>
		 #include "crc32c_private.h"
 
		 #include <stdint.h>
		@@ -60,7 +61,7 @@
		 // select header file for cpuid.
		 #if defined(WIN32)
		 #include <intrin.h>
		-#elif defined(__clang__) || defined(__GNUC__)
		+#elif defined(__clang__) || defined(__GNUC__) && !defined(__s390x__)
		 #include <cpuid.h>
		 #endif
 
		@@ -368,10 +369,10 @@ extern uint32_t crc32c_hw(const uint8_t* buf, size_t len, uint32_t crc_in);
		 // If SSE4.2 is available then hardware acceleration is used.
		 //
		 crc32c_function setup_crc32c() {
		-    const uint32_t SSE42 = 0x00100000;
		+//    const uint32_t SSE42 = 0x00100000;
 
			 crc32c_function f = crc32c_sw;
		-
		+/*
		 #if defined(WIN32)
			 std::array<int, 4> registers = {{0,0,0,0}};
			 __cpuid(registers.data(), 1);
		@@ -383,7 +384,7 @@ crc32c_function setup_crc32c() {
			 if (registers[2] & SSE42) {
				 f = crc32c_hw;
			 }
		-
		+*/
			 return f;
		 }
 		```

	6. `/<source_root>/couchbase/platform/tests/CMakeLists.txt`
 
 		```diff
 		@@ -7,7 +7,7 @@ ADD_SUBDIRECTORY(base64)
 		ADD_SUBDIRECTORY(biset)
 		ADD_SUBDIRECTORY(checked_snprintf)
 		ADD_SUBDIRECTORY(cjson)
		- ADD_SUBDIRECTORY(crc32)
		+ #ADD_SUBDIRECTORY(crc32)
 		ADD_SUBDIRECTORY(dirutils)
 		ADD_SUBDIRECTORY(gethrtime)
 		ADD_SUBDIRECTORY(gettimeofday)
 		```

	7. `/<source_root>/couchbase/goproj/src/github.com/couchbase/indexing/secondary/memdb/skiplist/skiplist.go `
 
 		```diff
		@@ -74,12 +74,13 @@ func NewWithConfig(cfg Config) *Skiplist {
				}
 
				if cfg.UseMemoryMgmt {
		-               s.freeNode = func(n *Node) {
		-                       if Debug {
		-                               debugMarkFree(n)
		-                       }
		-                       cfg.Free(unsafe.Pointer(n))
		-               }
		+                s.freeNode = func(*Node) {}
		+       //      s.freeNode = func(n *Node) {
		+       //              if Debug {
		+       //                      debugMarkFree(n)
		+       //              }
		+       //              cfg.Free(unsafe.Pointer(n))
		+       //      }
				} else {
						s.freeNode = func(*Node) {}
				}
 		```
 		
 	8.	`/<source_root>/couchbase/benchmark/src/cycleclock.h`
 
 		```diff
		@@ -82,6 +82,10 @@ inline BENCHMARK_ALWAYS_INLINE int64_t Now() {
   		uint64_t low, high;
   		__asm__ volatile("rdtsc" : "=a"(low), "=d"(high));
		return (high << 32) | low;
		+#elif defined(__s390x__)
		+  uint64_t res;
		+  __asm__ volatile("stck %0" : "=m"(res));
		+  return res;
		 #elif defined(__powerpc__) || defined(__ppc__)
		   // This returns a time-base, which is not always precisely a cycle-count.
		   int64_t tbl, tbu0, tbu1;
 		```

 	9.	`/<source_root>/couchbase/kv_engine/engines/ep/src/tagged_ptr.h`

 		```diff
 		#pragma once
 		
 		#include <memory>
 		-#if !__x86_64__ && !_M_X64
 		+#if !__x86_64__ && !_M_X64 && !__s390x__
 		#error "TaggedPtr is x64 specific code.  Not tested on other architectures"
 		#endif
 		```

*	Replace Boltdb package

	```bash
	cd ./godeps/src/github.com/
	mv boltdb boltdb_ORIG
	mkdir boltdb
	cd boltdb
	git clone https://github.com/boltdb/bolt.git
	cd bolt/
	git checkout v1.3.0
	```
  	
*	Add the  s390x crc32 support to the source code.

	```
	cd /<source_root>/
	git clone https://github.com/linux-on-ibm-z/crc32-s390x
	cd crc32-s390x
	export CC=/usr/bin/gcc
	make && sudo cp crc32-s390x.h /usr/local/include/
	sudo cp libcrc32_s390x.a /usr/local/lib/
	```

*	Set environment variables
  
	```bash
	export CB_MULTI_GO=0
	```

*	Install go tool yacc
 
	```bash
	export GOPATH=$HOME/go
	go get -u golang.org/x/tools/cmd/goyacc
    ```  

       
    *  Ubuntu  
	    ```bash
	    sudo cp $HOME/go/bin/goyacc /usr/lib/go-1.9/pkg/tool/linux_s390x/      
	    sudo chown root:root /usr/lib/go-1.9/pkg/tool/linux_s390x/goyacc      
	    sudo chmod -f 755 /usr/lib/go-1.9/pkg/tool/linux_s390x/goyacc         
	    sudo ln -sf /usr/lib/go-1.9/pkg/tool/linux_s390x/goyacc /usr/lib/go-1.9/pkg/tool/linux_s390x/yacc 
        ```	

* Replace `sys` package

	    
	    cd /<source_root>//couchbase/godeps/src/golang.org/x/
	    mv sys sys_orig
	    git clone https://github.com/linux-on-ibm-z/sys.git
        	

*	Run the make command and start the building procedure
 
	```bash
	cd /<source_root>/couchbase/
	make
	```		
	_**Note**: Sometimes couchbase will automatically install incompatible versions of go on RHEL and SLES. 
		   If the build fails with the message: `Failed running go install` Then run the following commands   before restarting the build._
	
	```bash
	cd /<source_root>/.cbdepscache/exploded/s390x
	rm -rf .cbdepscache/exploded/s390x
	sudo ln -s /usr/local/go .cbdepscache/exploded/s390x/
	cd /<source_root>/couchbase/
	make clean
	```	

 #### Step 4 : Start the server
			
*	Use the below command to start Couchbase Server

		/<source_root>/couchbase/install/bin/couchbase-server -- -noinput &
		
	You can view the Couchbase UI at   `http://hostname:8091`           
      

#### Reference:
http://www.couchbase.com/nosql-databases/couchbase-server