# Prerequisite

```
sudo apt-get install python3 python3-pip
sudo apt-get install python3-numpy python3-dev python3-pip python3-wheel
sudo apt-get install python3-mock
```
```
python3 -m pip install --upgrade pip
```
```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10
sudo update-alternatives --install /usr/bin/python-config python-config /usr/bin/python3-config 10
```

After install and then change
```
sudo update-alternatives --set python /usr/bin/python3
```


# Build

```
./configure

bazel build --config=opt //tensorflow/tools/pip_package:build_pip_package
bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg

pip uninstall /tmp/tensorflow_pkg/tensorflow-1.8.0-cp35-cp35m-linux_x86_64.whl
pip install /tmp/tensorflow_pkg/tensorflow-1.8.0-cp35-cp35m-linux_x86_64.whl --user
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

## Build Tensorflow Mobile JNI

```
bazel build --config=opt //tensorflow/java:libtensorflow_jni
```
This will drop for host arch (x86-64)

For ARM (WIP)
```
bazel build --config=opt //tensorflow/java:libtensorflow_jni \
 --crosstool_top=//external:android/crosstool \
 --host_crosstool_top=@bazel_tools//tools/cpp:toolchain \
 --cpu=armeabi-v7a
```
error:
```
clang: error: the clang compiler does not support '-march=native'
```