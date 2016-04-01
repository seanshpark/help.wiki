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

```
cmake -G "Ninja" \
-DCMAKE_INSTALL_PREFIX=(path to install llvm bin) \
-DCMAKE_CXX_FLAGS='-std=c++11' \
-DLLVM_ENABLE_DOXYGEN=Off \
-DLLVM_TARGETS_TO_BUILD="ARM;X86" \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=Off -DLLVM_BUILD_RUNTIME=Off \
-DLLVM_INCLUDE_TESTS=Off \
(path to llvm source)
```

#### Build in RPi2, Ubuntu Mate, 15.10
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