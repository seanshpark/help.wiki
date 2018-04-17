# Raspberry Pi SDL without X

## Build Tools

```
sudo apt-get install gcc make binutils-arm-linux-gnueabi
sudo apt-get install gcc-arm-linux-gnueabihf  g++-arm-linux-gnueabihf
```

## Libs

```
mkdir -p $HOME/rpi && cd $HOME/rpi
git clone https://github.com/raspberrypi/firmware

cd /opt
sudo cp -Rv $HOME/rpi/firmware/hardfp/opt/vc .
```

## Build SDL

Clone from https://github.com/SDL-mirror/SDL 

```
git checkout release-2.0.8
```

Configure for RPi
```
mkdir build
cd build

../configure \
--prefix=/opt/rpi \
--with-sysroot=$ROOTFS_ARM \
--host=arm-linux-gnueabihf \
--disable-pulseaudio \
--disable-esd \
--disable-video-mir \
--disable-video-wayland \
--disable-video-x11 \
--disable-video-opengl \
--disable-video-vulkan \
--enable-video-rpi=yes
```


Build in RPi native?
```
../configure \
--prefix=/opt/rpi \
--disable-pulseaudio \
--disable-esd \
--disable-video-mir \
--disable-video-wayland \
--disable-video-x11 \
--disable-video-opengl \
--disable-video-vulkan \
--enable-video-rpi=yes

make -j4
```

## Build SDL-ttf

```
mkdir build && cd build
../configure --prefix=/opt/rpi \
--host=arm-linux-gnueabihf

make
```