# Old history... just for records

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
