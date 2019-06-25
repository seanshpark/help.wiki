# Clang + LLDB (also for CoreCLR)

Reference:
* http://lldb.llvm.org/build.html#BuildingLldbOnLinux

### 0) prepare `arm-rootfs-xenial` with CoreCLR tool, for Ubuntu 16.04

TO-BE-CHECKED

```
# prepare arm-linux rootfs, in coreclr folder
cd (coreclr folder)
sudo ROOTFS_DIR=$HOME/v/rootfs/arm-xenial/ ./cross/build-rootfs.sh arm xenial

# additional dlls
sudo chroot $HOME/v/rootfs/arm-xenial/ apt-get -y install lzma-dev liblzma5 \
     zlib1g-dev zlib1g openssl libssl-dev libcurl4-openssl-dev libkrb5-dev \
     libxml2-dev python-dev

# fix lib files sym link (for corefx): do need to do this. just leaving here for historical reason.
cd $HOME/v/rootfs/arm-xenial/usr/lib/arm-linux-gnueabihf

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
sudo chroot $HOME/v/rootfs/arm-xenial/ apt-get -y upgrade
```

### 1) get the source
```
cd $HOME/github/seanshpark
git clone git@github.com:seanshpark/llvm.git
   git remote add ups git@github.com:llvm-mirror/llvm

cd llvm/tools
git clone git@github.com:seanshpark/clang.git
   git remote add ups git@github.com:llvm-mirror/clang
git clone git@github.com:seanshpark/lldb.git
   git remote add ups git@github.com:llvm-mirror/lldb

# below two won't compile. ignore these.
cd llvm/projects
git clone git@github.com:seanshpark/libcxx.git
   git remote add ups git@github.com:llvm-mirror/libcxx
git clone git@github.com:seanshpark/compiler-rt.git
    git remote add ups git@github.com:llvm-mirror/compiler-rt

```

### 2) checkout release_80 branch
```
# branch exist for latest fork
git checkout release_80

# checkout from upstream
git checkout release_80
git push --set-upstream origin release_80
```

### 3) build for x86_64 and install; needed to cross build for arm
```
# create build folder
mkdir -p $HOME/github/seanshpark/llvm.build
cd $HOME/github/seanshpark/llvm.build

# configure
cmake -G "Ninja" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$HOME/bin/llvm-80 \
-DLLVM_INCLUDE_TESTS=0 \
-DLLVM_TARGETS_TO_BUILD='ARM;X86;AArch64' \
$HOME/github/seanshpark/llvm

# other options
-DLLVM_ENABLE_DOXYGEN=0 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 \
-DLLVM_BUILD_RUNTIME=0 \
-DLLDB_DISABLE_LIBEDIT=1 \
-DLLDB_DISABLE_CURSES=1 \
-DLLDB_DISABLE_PYTHON=1 \


# build
cmake --build .

# install
cmake --build . --target install
```

#### 3-1) copy `clang-tblgen` file to `$HOME/bin/llvm-80/bin`

This file isn't installed.
```
cp -v ./bin/clang-tblgen $HOME/bin/llvm-80/bin/.
```

#### 3-2) make a symbolic link
```
cd ~/bin
ln -s llvm-80 llvm

```

#### 3-3) add `~/bin/llvm/bin` to path in `.profile`
```
# llvm
PATH=$HOME/bin/llvm/bin:$PATH
export LD_LIBRARY_PATH=$HOME/bin/llvm/lib:$LD_LIBRARY_PATH
```

### 4) cross build for arm-linux (RPi2, ubuntu 16.04, xenial)

TO-BE-CHECKED

```
# change into build for arm
mkdir -p $HOME/v/build/llvm-3.8.arm.xenial
cd $HOME/v/build/llvm-3.8.arm.xenial

# configure
export ROOTFS_ARM=$HOME/v/rootfs/arm-xenial

cmake -G "Ninja" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$HOME/v/bin/llvm-3.8-arm \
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
$HOME/v/src/llvm

# build
cmake --build .

# install
cmake --build . --target install
```

### 5) native build in x86 32bit (obsolete)

```
mkdir -p $HOME/v/build/build-38.x86
cd $HOME/v/build/build-38.x86

# configure
cmake -G "Ninja" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$HOME/v/bin/llvm-3.8.x86 \
-DLLVM_ENABLE_DOXYGEN=0 -DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=0 -DLLVM_BUILD_RUNTIME=0 -DLLVM_INCLUDE_TESTS=0 \
-DLLVM_TARGETS_TO_BUILD='ARM;X86' \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
$HOME/v/src/llvm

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


## MIEngine

https://github.com/Microsoft/MIEngine/issues/238