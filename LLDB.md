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
cmake -G "Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=(path to llvm bin) \
-DCMAKE_CXX_FLAGS='-std=c++11' \
-DLLVM_ENABLE_DOXYGEN=Off \
-DLLVM_TARGETS_TO_BUILD="ARM;X86" \
-DLLDB_DISABLE_LIBEDIT=1 -DLLDB_DISABLE_CURSES=1 -DLLDB_DISABLE_PYTHON=1 \
-DLLVM_ENABLE_TERMINFO=0 \
-DLLVM_INCLUDE_EXAMPLES=Off -DLLVM_BUILD_RUNTIME=Off \
-DLLVM_INCLUDE_TESTS=Off \
(path to llvm source)
```
