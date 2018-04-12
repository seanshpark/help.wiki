# Raspberry Pi SDL without X

## Source

Clone from https://github.com/SDL-mirror/SDL

It's more than 160MB, as of writing.

## Build Tools

```
sudo apt-get install gcc make binutils-arm-linux-gnueabi
sudo apt-get install gcc-arm-linux-gnueabihf  g++-arm-linux-gnueabihf
```

## Build

Configure for RPi
```
mkdir build
cd build

../configure \
--prefix=/opt/rpi \
--host=arm-linux-gnueabihf \
--disable-pulseaudio \
--disable-esd \
--disable-video-mir \
--disable-video-wayland \
--disable-video-x11 \
--disable-video-opengl \
--disable-video-opengles \
--disable-video-vulkan \
--enable-video-rpi=yes
```

Re