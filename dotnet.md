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