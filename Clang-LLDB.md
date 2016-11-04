## Clang+LLDB for CoreCLR

Reference:
* http://lldb.llvm.org/build.html#BuildingLldbOnLinux

### 0) prepare `arm-rootfs-xenial` with CoreCLR tool, for Ubuntu 16.04

```
# prepare arm-linux rootfs, in coreclr folder
cd (coreclr folder)
sudo ROOTFS_DIR=$HOME/usbdisk/arm-rootfs-xenial/ ./cross/build-rootfs.sh arm xenial

# additional dlls
sudo chroot $HOME/usbdisk/arm-rootfs-xenial/ apt-get -y install lzma-dev liblzma5 \
     zlib1g-dev zlib1g openssl libssl-dev libcurl4-openssl-dev libkrb5-dev \
     libxml2-dev python-dev

# fix lib files sym link (for corefx)
cd $HOME/usbdisk/arm-rootfs-xenial/usr/lib/arm-linux-gnueabihf

sudo mv libcom_err.so libcom_err.so.x
sudo mv libcrypto.so libcrypto.so.x
sudo mv libz.so libz.so.x
sudo mv libssl.so libssl.so.x
sudo mv libexpat.so libexpat.so.x

sudo ln -s ../../../lib/arm-linux-gnueabihf/libcom_err.so.2 libcom_err.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libcrypto.so.1.0.0 libcrypto.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libz.so.1.2.8 libz.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libssl.so.1.0.0 libssl.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libexpat.so.1.6.0 libexpat.so

# upgrade to latest packages
sudo chroot $HOME/usbdisk/arm-rootfs-xenial/ apt-get -y upgrade
```

### 1) get the source
```
cd $HOME/usbdisk/sean64/github/llvm-mirror
git clone https://github.com/llvm-mirror/llvm.git
cd llvm/tools
git clone https://github.com/llvm-mirror/clang.git
git clone https://github.com/llvm-mirror/lldb.git
```

### 2) checkout 3.8 branch
```
cd $HOME/usbdisk/sean64/github/llvm-mirror/llvm
git checkout release_38
cd tools/clang
git checkout release_38
cd ../lldb
git checkout release_38
```

### 3) build for x86_64 and install; needed to cross build for arm
```
# create build folder
mkdir $HOME/usbdisk/sean64/bin/llvm-3.8
cd $HOME/usbdisk/sean64/bin/llvm-3.8

# configure
cmake -G "Ninja" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$HOME/usbdisk/sean64/bin/llvm-3.8 \
-DLLVM_ENABLE_DOXYGEN=0 -DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 -DLLVM_BUILD_RUNTIME=0 -DLLVM_INCLUDE_TESTS=0 \
-DLLVM_TARGETS_TO_BUILD='ARM;X86;AArch64' \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
$HOME/usbdisk/sean64/github/llvm-mirror/llvm

# build
cmake --build .

# install
cmake --build . --target install
```

#### 3-1) copy `clang-tblgen` file to `/home/maxwell/bin/llvm-3.8/bin` folder. it isn't installed.
```
cp -v ./bin/clang-tblgen $HOME/usbdisk/sean64/bin/llvm-3.8/bin/.
```

#### 3-2) make a symbolic link
```
cd ~/bin
ln -s $HOME/usbdisk/sean64/bin/llvm-3.8 llvm-3.8
ln -s llvm-3.8 llvm

```

#### 3-3) add `~/bin/llvm/bin` to path in `.profile`
```
# llvm
PATH=$HOME/bin/llvm/bin:$PATH
export LD_LIBRARY_PATH=$HOME/bin/llvm/lib:$LD_LIBRARY_PATH
```

### 4) cross build for arm-linux (RPi2, ubuntu 16.04, xenial)
```
# change into build for arm
mkdir $HOME/usbdisk/sean64/bin/llvm-3.8.arm.xenial
cd $HOME/usbdisk/sean64/bin/llvm-3.8.arm.xenial

# configure
export ROOTFS_ARM=$HOME/usbdisk/arm-rootfs-xenial

cmake -G "Ninja" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$HOME/usbdisk/rpi2.xenial/bin/llvm-3.8 \
-DCMAKE_CROSSCOMPILING=1 \
-DCMAKE_LIBRARY_ARCHITECTURE=arm-linux-gnueabihf \
-DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc \
-DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++ \
-DLLVM_TABLEGEN=$HOME/bin/llvm-3.8/bin/llvm-tblgen \
-DCLANG_TABLEGEN=$HOME/bin/llvm-3.8/bin/clang-tblgen \
-DLLVM_HOST_TRIPLE=arm-linux-gnueabihf \
-DLLVM_TARGET_ARCH='ARM;AArch64' \
-DLLVM_TARGETS_TO_BUILD='ARM;AArch64' \
-DLLVM_INCLUDE_TESTS=0 \
-DLLVM_ENABLE_TERMINFO=0 -DLLVM_ENABLE_PIC=1 \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=0 \
-DCMAKE_C_FLAGS="-isystem $ROOTFS_ARM/usr/include -I$ROOTFS_ARM/usr/include/arm-linux-gnueabihf" \
-DCMAKE_CXX_FLAGS="-isystem $ROOTFS_ARM/usr/include -I$ROOTFS_ARM/usr/include/arm-linux-gnueabihf" \
-DLIBXML2_LIBRARIES="$ROOTFS_ARM/usr/lib/arm-linux-gnueabihf/libxml2.so.2" \
-DLIBXML2_INCLUDE_DIR="$ROOTFS_ARM/usr/include/libxml2" \
-DPYTHON_INCLUDE_DIR="$ROOTFS_ARM/usr/include/python2.7" \
-DPYTHON_LIBRARY="$ROOTFS_ARM/usr/lib/python2.7/config-arm-linux-gnueabihf/libpython2.7.so" \
$HOME/usbdisk/sean64/github/llvm-mirror/llvm

# build
cmake --build .

# install
cmake --build . --target install
```

### 5) native build x86 32bit

```
mkdir $HOME/usbdisk/x86/github/llvm-mirror/build-38.x86
cd $HOME/usbdisk/x86/github/llvm-mirror/build-38.x86

# configure
cmake -G "Ninja" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$HOME/bin/llvm-3.8 \
-DLLVM_ENABLE_DOXYGEN=0 -DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 -DLLVM_BUILD_RUNTIME=0 -DLLVM_INCLUDE_TESTS=0 \
-DLLVM_TARGETS_TO_BUILD='ARM;X86' \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
$HOME/usbdisk/x86/github/llvm-mirror/llvm

# build
cmake --build .

# install
cmake --build . --target install

```


## Using LLDB

### disassemble
```
dis -A thumbv7 -b -s (start address)
dis -A thumbv7 -b -s (start address) -e (end address)
```
_default seems to be ARM so need to set architecture to thumbv7_


### logs

to view function call logs by module(?), use as below.

```
log enable --stack lldb process
log enable --stack lldb target
log enable --stack lldb breakpoints
log enable --stack lldb api
...
```

## Articles

* [How debuggers work](http://eli.thegreenplace.net/2011/01/23/how-debuggers-work-part-1.html)
* [Dancing in the Debugger](https://www.objc.io/issues/19-debugging/lldb-debugging/)
* [How debuggers work](http://www.alexonlinux.com/how-debugger-works)


## Old history... just for records

#### Get the source
* lldb-mirror
```
git clone https://github.com/llvm-mirror/llvm.git
cd llvm/tools
git clone https://github.com/llvm-mirror/clang.git
git clone https://github.com/llvm-mirror/lldb.git
cd ../..
mkdir llvm-build
cd llvm-build
```



#### Build in linux
* http://lldb.llvm.org/build.html#BuildingLldbOnLinux

`master` branch
```
cmake -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=/home/maxwell/bin/llvm-3.9 \
-DCMAKE_CXX_FLAGS='-std=c++11' \
-DLLVM_ENABLE_DOXYGEN=Off \
-DLLVM_TARGETS_TO_BUILD="ARM;X86" \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=Off -DLLVM_BUILD_RUNTIME=Off \
-DLLVM_INCLUDE_TESTS=Off \
/home/maxwell/usbdisk/x86/llvm-mirror.git
```

`release_36` branch
* checkout `release_36` branch from `llvm` itself and `tools/clang`, `tools/lldb` folder
* fix for disable_python
```
diff --git a/CMakeLists.txt b/CMakeLists.txt
index 26b641f..71980b6 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -365,7 +365,7 @@ set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${LLDB_COMPILE_FLAGS}")

 #add_subdirectory(include)
 add_subdirectory(docs)
-if (NOT CMAKE_SYSTEM_NAME MATCHES "Windows" OR NOT LLDB_DISABLE_PYTHON)
+if (NOT CMAKE_SYSTEM_NAME MATCHES "Windows" AND NOT LLDB_DISABLE_PYTHON)
   add_subdirectory(scripts)
 endif ()
 add_subdirectory(source)
```
* build
```
cmake  -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=/home/maxwell/bin/llvm-3.6 \
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_TARGETS_TO_BUILD="ARM;X86" \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 -DLLVM_BUILD_RUNTIME=0 \
-DLLVM_INCLUDE_TESTS=0 \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
/home/maxwell/usbdisk/x86/llvm-mirror.git
```
* install
```
cmake --build . --target install
# need to copy clang-tblgen
cp bin/clang-tblgen /home/maxwell/bin/llvm-3.6/bin/.
```

#### Build in RPi2, Ubuntu Mate, 15.10
takes very long time, don't do this...
```
cmake -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=(path to install llvm bin) \
-DLLVM_ENABLE_DOXYGEN=Off \
-DLLVM_TARGETS_TO_BUILD="ARM" \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=Off -DLLVM_INCLUDE_TESTS=Off \
-DLLVM_BUILD_RUNTIME=Off \
(path to llvm source)
```
But unfortunately fails with out of memory
```
/usr/bin/ld: fatal error: ../../../../bin/clang-3.9:
mmap: failed to allocate 1102386424 bytes for output file: Cannot allocate memory
```

Try with `RelWithDebugInfo`, http://llvm.org/docs/GettingStarted.html#compiling-the-llvm-suite-source-code
```
cmake -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=(path to install llvm bin) \
-DLLVM_ENABLE_DOXYGEN=Off \
-DLLVM_TARGETS_TO_BUILD="ARM" \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=Off -DLLVM_INCLUDE_TESTS=Off \
-DLLVM_BUILD_RUNTIME=Off \
-DCMAKE_BUILD_TYPE=RelWithDebInfo \
(path to llvm source)
```

#### Build in x86 (32bit) for native

Get the source
```
# clone
cd $NETCORE
mkdir llvm; cd llvm
git clone https://github.com/seanshpark/llvm.git
cd llvm/tools
git clone https://github.com/seanshpark/clang.git
git clone https://github.com/seanshpark/lldb.git

# checkout 3.8 branch
cd $NETCORE/llvm/llvm
git checkout release_38-arm7l
cd tools/clang
git checkout release_38
cd ../lldb
git checkout release_38-arm7l
```

Build
```
mkdir $NETCORE/llvm/build-38.x86
cd $NETCORE/llvm/build-38.x86

cmake  -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=/home/maxwell/bin/llvm-3.8 \
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_TARGETS_TO_BUILD="ARM;X86" \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 -DLLVM_BUILD_RUNTIME=0 \
-DLLVM_INCLUDE_TESTS=0 \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
$NETCORE/llvm/llvm

copy bin/tblgen-clang to /home/maxwell/bin/llvm-3.8
```

#### Build in x86 (32bit) for ARM

* use coreclr/cross to prepare `arm-linux-gnueabihf` image

```
sudo chroot /home/maxwell/usbdisk/zimg_arm_ubuntu_1510 apt-get -y install libxml2-dev libicu-dev 

cmake  -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=/home/maxwell/bin/llvm-3.6.arm \
-DCMAKE_CROSSCOMPILING=1 \
-DCMAKE_C_COMPILER=arm-linux-gnueabihf-gcc \
-DCMAKE_CXX_COMPILER=arm-linux-gnueabihf-g++ \
-DCMAKE_LIBRARY_ARCHITECTURE=arm-linux-gnueabihf \
-DLLVM_TABLEGEN=/home/maxwell/bin/llvm-3.6/bin/llvm-tblgen \
-DCLANG_TABLEGEN=/home/maxwell/bin/llvm-3.6/bin/clang-tblgen \
-DLLVM_HOST_TRIPLE=arm-linux-gnueabihf \
-DLLVM_DEFAULT_TARGET_TRIPLE=arm-linux-gnueabihf \
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_TARGET_ARCH=ARM \
-DLLVM_TARGETS_TO_BUILD="ARM" \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 -DLLVM_BUILD_RUNTIME=0 -DLLVM_INCLUDE_TESTS=0 \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
-DCMAKE_C_FLAGS="-isystem /home/maxwell/usbdisk/zimg_arm_ubuntu_1510/usr/include/arm-linux-gnueabihf -isystem /home/maxwell/usbdisk/zimg_arm_ubuntu_1510/usr/include" \
-DCMAKE_CXX_FLAGS="-isystem /home/maxwell/usbdisk/zimg_arm_ubuntu_1510/usr/include/arm-linux-gnueabihf -isystem /home/maxwell/usbdisk/zimg_arm_ubuntu_1510/usr/include" \
-DLIBXML2_INCLUDE_DIR=/home/maxwell/usbdisk/zimg_arm_ubuntu_1510/usr/include/libxml2 \
-DLIBXML2_LIBRARIES=/home/maxwell/usbdisk/zimg_arm_ubuntu_1510/usr/lib/arm-linux-gnueabihf/libxml2.so \
/home/maxwell/usbdisk/x86/llvm-mirror.git
```

## MIEngine

https://github.com/Microsoft/MIEngine/issues/238