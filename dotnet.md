## dotnet for ARM with LLVM-3.8

Follow https://github.com/seanshpark/help/wiki/LLDB#lldbclang-for-coreclr to prepare LLVM-3.8
* this needs update...

### Environment
```
export NETCORE=$HOME/usbdisk/sean64/netcore
export ARM_ROOTFS_DIR=$HOME/usbdisk/arm-rootfs-xenial
export ARM_LLVM_38=$HOME/usbdisk/rpi2/bin/llvm-3.8
```

* set `NETCORE` to where CoreCLR, CoreFX and build scripts resides
* set `ARM_ROOTFS_DIR` to ARM RootFS
* set `ARM_LLVM_38` to LLVM-3.8 ARM installation 

### Prepare ARM root fs
```
# prepare arm-linux rootfs for coreclr
cd $NETCORE/coreclr
sudo ROOTFS_DIR=$ARM_ROOTFS_DIR/ ./cross/build-rootfs.sh arm xenial

# additional dlls
sudo chroot $ARM_ROOTFS_DIR apt-get -y install lzma-dev liblzma5 \
      zlib1g-dev zlib1g openssl libssl-dev libcurl4-openssl-dev \
      libkrb5-dev libxml2-dev

# lib files needs sym link fixed(for corefx)
cd $ARM_ROOTFS_DIR/usr/lib/arm-linux-gnueabihf

sudo mv libcom_err.so libcom_err.so.x
sudo mv libcrypto.so libcrypto.so.x
sudo mv libz.so libz.so.x
sudo mv libssl.so libssl.so.x
sudo mv libexpat.so libexpat.so.x

sudo ln -s ../../../lib/arm-linux-gnueabihf/libcom_err.so.2 libcom_err.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libcrypto.so.1.0.0 libcrypto.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libz.so.1.2.8 libz.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libssl.so.1.0.0 libssl.so
sudo ln -s ../../../lib/arm-linux-gnueabihf/libexpat.so.1.6.0 libexpat.so
```

### NET Core build scripts
```
cd $NETCORE
git clone git@github.com:seanshpark/netcore_bin.git
```

### CoreCLR / CoreFX for ARM with LLVM-3.8

```
cd $NETCORE
BASE_PATH=$NETCORE ROOTFS_DIR=$ARM_ROOTFS_DIR LLVM_ARM_HOME=$ARM_LLVM_38 \
./netcore_bin/dotnet-build-arm.sh clean debug coreclr corefx
```


# OLD

### CoreCLR for ARM with LLVM-3.8

```
# assume llvm-3.8 build from source is installed at
# /home/maxwell/xp_seanrpi2/llvm/install-38.arm/llvm

# build coreclr
ROOTFS_DIR=/home/maxwell/zarm-rootfs-wily \
LLVM_ARM_HOME=/home/maxwell/xp_seanrpi2/llvm/install-38.arm \
./build.sh arm cross skipmscorlib clang3.8

# copy to RPi2 NFS
cp -R bin/Product/Linux.arm.Debug/* /home/maxwell/xp_seanrpi2/dotnet.38/.
```

### CoreFX for ARM with LLVM-3.8

```
# build native
ROOTFS_DIR=/home/maxwell/zarm-rootfs-wily \
LLDB_LIB_DIR=/home/maxwell/xp_seanrpi2/llvm/install-38.arm/lib \
LLDB_INCLUDE_DIR=/home/maxwell/xp_seanrpi2/llvm/install-38.arm/include \
./build-native.sh -SkipTests=True -buildArch=arm -CleanAllProjects -- cross clang3.8

# build managed
./build-managed.sh -buildArch=arm -os=Linux -skiptests

```
 
### using test overlay

Better way to to prepare DLL files seems to be using unit test overlay folder.

### using copycorefx.sh script to prepare run environment
```
# copy to RPi2 NFS
../copycorefx.sh `pwd` Linux Debug /home/maxwell/xp_seanrpi2/dotnet.38
```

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
            cp -vf $1/$file/$file.dll $2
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

echo ">>> " $__CoreFXDir/bin/Unix.AnyCPU.$__BuildType $__Destination
copy_assemblies $__CoreFXDir/bin/Unix.AnyCPU.$__BuildType $__Destination

echo ">>> " $__CoreFXDir/bin/$__BuildOS.AnyCPU.$__BuildType $__Destination
copy_assemblies $__CoreFXDir/bin/$__BuildOS.AnyCPU.$__BuildType $__Destination

echo ">>> do manual cp $__CoreFXDir/bin/$__BuildOS.(?).$__BuildType/Native/*.so $__Destination"
```


## Debug CoreCLR with tests

1) build CoreCLR with tests also in Windows

2) Follow https://github.com/dotnet/coreclr/blob/master/Documentation/building/debugging-instructions.md#debugging-coreclr-on-windows to setup VS2015 for debugging


3) create a folder
* copy all CoreCLR files in `coreclr\bin\Product\Windows_NT.x64.Debug`
* copy all files in `coreclr\bin\tests\Windows_NT.x64.Debug\Tests\Core_Root`
* copy unit test file want to debug

4) in VS2015, proj properties, set environment to 3) path/files


## Inside CoreCLR

### PAL SEH
`SEH` for [Structured Exception Handling](https://msdn.microsoft.com/en-us/library/windows/desktop/ms680657(v=vs.85).aspx)

This is what I've found in the source.
* src/inc/palclr.h, Line 222, [Here](https://github.com/dotnet/coreclr/blob/master/src/inc/palclr.h#L222)

### EXCEPTION_RECORD

in pal.h
```
typedef struct _EXCEPTION_RECORD {
    DWORD ExceptionCode;
    DWORD ExceptionFlags;
    struct _EXCEPTION_RECORD *ExceptionRecord;
    PVOID ExceptionAddress;
    DWORD NumberParameters;
    ULONG_PTR ExceptionInformation[EXCEPTION_MAXIMUM_PARAMETERS];
} EXCEPTION_RECORD, *PEXCEPTION_RECORD;
```

in lldbservices.h
```
// This copy of the "64" bit record has been modified
// by removing the alignment field to make it the same
// as the _EXCEPTION_RECORD used in the pal defined in 
// pal.h.
typedef struct _EXCEPTION_RECORD64 {
    DWORD ExceptionCode;
    DWORD ExceptionFlags;
    DWORD64 ExceptionRecord;
    DWORD64 ExceptionAddress;
    DWORD NumberParameters;
    DWORD64 ExceptionInformation[EXCEPTION_MAXIMUM_PARAMETERS];
} EXCEPTION_RECORD64, *PEXCEPTION_RECORD64;
```

Is this safe for 32bit? 





# Old... for history

### CoreCLR cross for arm-linux

qemu
* https://github.com/dotnet/coreclr/blob/master/Documentation/building/cross-building.md
```
sudo apt-get install qemu qemu-user-static binfmt-support debootstrap
```

build coreclr
```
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
sudo mount -o loop,offset=68157440 -t ext4 ubuntu-mate-15.10.3-desktop-armhf-raspberry-pi-2.img /mnt/partition
```

4) give `ROOTFS_DIR=` to the mount folder of RPi2 image


> To do...
* packages needs install, that may need to run in RPi2 or with chroot


#### debug coreclr

Turn on log
```
export PAL_DBG_CHANNELS="+all.all"
```

Turn off log
```
unset PAL_DBG_CHANNELS
```

## etc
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