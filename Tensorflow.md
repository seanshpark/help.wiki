# Build

```
./configure

bazel build --config=opt //tensorflow/tools/pip_package:build_pip_package
bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg

pip uninstall /tmp/tensorflow_pkg/tensorflow-1.6.0rc0-cp27-cp27mu-linux_x86_64.whl
pip install /tmp/tensorflow_pkg/tensorflow-1.6.0rc0-cp27-cp27mu-linux_x86_64.whl --user
```
Ref: https://www.tensorflow.org/install/install_sources

## Build with CMake

```
cd tensorflow
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../tensorflow/contrib/cmake
make
```
