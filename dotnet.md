Check
1)
```
https://www.myget.org/F/dotnet-buildtools/FindPackagesById()?id='Microsoft.DotNet.BuildTools'
```
2) 
```
corefx/Tools/dotnetcli/bin/dotnet restore ./project.json \
--packages ./packages/ \
--source https://www.myget.org/F/dotnet-buildtools/
```

### CI
* http://dotnet-ci.cloudapp.net/job/dotnet_coreclr/job/master/


### CoreCLR cross for arm-linux

build coreclr
```
# prepare arm-linux rootfs for coreclr
sudo ROOTFS_DIR=~/arm-rootfs-coreclr/ ./cross/build-rootfs.sh arm
# build
ROOTFS_DIR=~/arm-rootfs-coreclr/ ./build.sh clean arm cross verbose skipmscorlib
```

build mscorlib in Windows
```
build.cmd linuxmscorlib arm
```

### CoreFX cross for arm-linux
```
# prepare arm-linux rootfs for corefx
sudo ROOTFS_DIR=~/arm-rootfs-corefx/ ./cross/build-rootfs.sh arm
ROOTFS_DIR=~/arm-rootfs-corefx/ ./build.sh clean arm verbose managed skiptests
```


### mounting RPi image file

1) download image file, ex) ubuntu-mate-15.10.3-desktop-armhf-raspberry-pi-2.img

2) get the root fs position
```
parted ubuntu-mate-15.10.3-desktop-armhf-raspberry-pi-2.img

unit B
p

Number  Start      End          Size         Type     File system  Flags
 1      1048576B   68157439B    67108864B    primary  fat16        boot, lba
 2      68157440B  3932159999B  3864002560B  primary  ext4
```

3) mount
```
sudo mount -o loop,offset=68157440 -t ext4 ubuntu-mate-15.10.3-desktop-armhf-raspberry-pi-2.img.img /mnt/partition
```

4) give `ROOTFS_DIR=` to the mount folder of RPi2 image
