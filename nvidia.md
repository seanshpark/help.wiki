## Install
(what is this?)
```
sudo apt install ubuntu-drivers-common
```
```
ubuntu-drivers devices
```
this shows something like this
```
== /sys/devices/pci0000:00/0000:00:01.0/0000:01:00.0 ==
modalias : pci:v000010DEd00001C82sv000010DEsd000011BFbc03sc00i00
vendor   : NVIDIA Corporation
model    : GP107 [GeForce GTX 1050 Ti]
driver   : nvidia-driver-390 - distro non-free recommended
driver   : xserver-xorg-video-nouveau - distro free builtin
```
auto install
```
sudo ubuntu-drivers autoinstall
```

## cuda tool kit 10.0
- https://developer.nvidia.com/cuda-downloads
```
sudo ./cuda_10.0.130_410.48_linux.run
```

message
> Please make sure that
>  -   PATH includes /usr/local/cuda-10.0/bin
>  -   LD_LIBRARY_PATH includes /usr/local/cuda-10.0/lib64, or, add /usr/local/cuda-10.0/lib64 to /etc/ld.so.conf and run ldconfig as root
>
> To uninstall the CUDA Toolkit, run the uninstall script in /usr/local/cuda-10.0/bin
> To uninstall the NVIDIA Driver, run nvidia-uninstall
> 
> Please see CUDA_Installation_Guide_Linux.pdf in /usr/local/cuda-10.0/doc/pdf for detailed information on setting up CUDA.
> 
> Logfile is /tmp/cuda_install_7988.log


A test
```
 ./matrixMulCUBLAS
[Matrix Multiply CUBLAS] - Starting...
GPU Device 0: "GeForce GTX 1050 Ti" with compute capability 6.1

GPU Device 0: "GeForce GTX 1050 Ti" with compute capability 6.1

MatrixA(640,480), MatrixB(480,320), MatrixC(640,320)
Computing result using CUBLAS...done.
Performance= 1201.25 GFlop/s, Time= 0.164 msec, Size= 196608000 Ops
Computing result using host CPU...done.
Comparing CUBLAS Matrix Multiply with CPU results: PASS

NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.
```

## cuda tool kit 9.1
```
sudo apt install nvidia-cuda-toolkit
```



