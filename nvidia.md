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
TBD
```

## cuda tool kit 9.1
```
sudo apt install nvidia-cuda-toolkit
```



