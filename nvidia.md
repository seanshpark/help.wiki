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


## cuda tool kit 9.1
```
sudo apt install nvidia-cuda-toolkit
```



