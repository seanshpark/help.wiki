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
sudo ROOTFS_DIR=~/arm-rootfs-wily/ ./cross/build-rootfs.sh arm
# additional dlls
sudo chroot /home/maxwell/zarm-rootfs-wily apt-get -y install lzma-dev liblzma5 \
      zlib1g-dev zlib1g openssl libssl-dev libcurl4-openssl-dev libkrb5-dev 

# lib files needs sym link fixed(for corefx)
cd ~/zarm-rootfs-wily/usr/lib/arm-linux-gnueabihf
sudo mv libcrypto.so libcrypto.so.x
sudo mv libz.so libz.so.x
sudo mv libssl.so libssl.so.x
sudo ln -s ../../../lib/arm-linux-gnueabihf/libcrypto.so.1.0.0  libcrypto.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libz.so.1.2.8 libz.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libssl.so.1.0.0 libssl.so
 
# build
ROOTFS_DIR=~/arm-rootfs-wily/ ./build.sh clean arm cross verbose skipmscorlib
```

build mscorlib in Windows
```
build.cmd linuxmscorlib arm
```

### CoreFX cross for arm-linux

Build
```
# prepare arm-linux rootfs for corefx
sudo ROOTFS_DIR=~/arm-rootfs-corefx/ ./cross/build-rootfs.sh arm
ROOTFS_DIR=~/arm-rootfs-corefx/ ./build.sh clean arm verbose managed skiptests
```

Copy CoreFX DLLs with below script
```
../copycorefx.sh `pwd` Linux Debug (dest folder)
```

Copy System.Native.so file
```
cp ./bin/Linux.arm.Debug/Native/System.Native.so (dest folder)
```


### mounting RPi image file: experimental... not finished.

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


### copy corefx to one folder
```
#!/usr/bin/env bash

usage()
{
    echo "Usage: $0 CoreFx BuildOS BuildType Destination"
    echo "CoreFX: corefx folder"
    echo "BuildOS can be: Windows_NT, Linux, OSX, FreeBSD"
    echo "BuildType can be: Debug, Release"
    echo "Destination is the folder where assemblies will be copied over"

    exit 1
}

copy_assemblies()
{
for file in `ls -1 $1`; do
    if [ -d $1/$file ]; then
        if [ -f $1/$file/$file.dll ]; then
            cp -n $1/$file/$file.dll $2
        fi
    fi
done
}

if [ $# -lt 4 ]; then
    usage
    exit 1
else
    __CoreFXDir=$1
    __BuildOS=$2
    __BuildType=$3
    __Destination=$4
fi

echo "Building CoreFX $1 assemblies $2.$3 into $4"

#__CoreFXDir=$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )


echo ">>> " $__CoreFXDir/bin/AnyOS.AnyCPU.$__BuildType $__Destination
copy_assemblies $__CoreFXDir/bin/AnyOS.AnyCPU.$__BuildType $__Destination

echo ">>> " $__CoreFXDir/bin/$__BuildOS.AnyCPU.$__BuildType $__Destination
copy_assemblies $__CoreFXDir/bin/$__BuildOS.AnyCPU.$__BuildType $__Destination
```

#### debug coreclr

Turn on log
```
export PAL_DBG_CHANNELS="+all.all"
```

Turn off log
```
unset PAL_DBG_CHANNELS
```
