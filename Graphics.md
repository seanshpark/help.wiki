# Common Graphics for x86 PC and RPi2
For both Ubuntu with/without X11 and Raspberry Pi 2/3 on Ubuntu

### Purpose
Simple windowless graphics to display Image(texture)/2D/3D

# SDL

## Build

1) Download source
* https://www.libsdl.org/download-2.0.php

2) Build on x86_64

Prerequisite
```
sudo apt-get install xorg-dev
```

Build and Install
```
mkdir -p ~/v/build/sdl2
cd ~/v/build/sdl2

$HOME/v/src/SDL2-2.0.5/configure \
--prefix=$HOME/v/local \
--disable-pulseaudio --disable-esd --disable-video-mir \
--disable-video-wayland --disable-video-opengl \
--with-x

make -j3
make install
```

Add to environment
```
# add $HOME/v/local/bin to PATH
# add $HOME/v/local/lib to LD_LIBRARY_PATH
```

3) Build on RPi2

```
mkdir -p ~/v/build/sdl2.arm.xenial
cd ~/v/build/sdl2.arm.xenial

$HOME/v/src/SDL2-2.0.5/configure \
--prefix=$HOME/usbmem/local \
--disable-pulseaudio --disable-esd --disable-video-mir \
--disable-video-wayland

make -j4
make install
```


## SDL Tutorial

* http://www.willusher.io/pages/sdl2/
* https://wiki.libsdl.org/Tutorials


