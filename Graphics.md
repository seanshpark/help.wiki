# Common Graphics for x86 PC and RPi2/3
For both Ubuntu with/without X11 and Raspberry Pi 2/3 on Ubuntu

### Purpose
Simple windowless graphics to display Image(texture)/2D/3D

# SDL

## Source

* https://www.libsdl.org/download-2.0.php
* https://github.com/seanshpark/SDL from https://github.com/SDL-mirror/SDL
* https://github.com/seanshpark/SDL_ttf from https://github.com/SDL-mirror/SDL_ttf

## Build on x86_64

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

## Build on RPi2/3

```
cd SDL
mkdir -p build.arm
cd build.arm

../configure --prefix=/opt/rpi \
--disable-pulseaudio --disable-esd --disable-video-mir \
--disable-video-wayland --disable-video-x11 --without-x \
--disable-video-opengl --disable-video-vulkan \
--enable-video-opengles --enable-video-opengles1 \
--enable-video-opengles2 \
--enable-video-rpi \
--enable-video-directfb

make -j1
sudo make install
```

## SDL Tutorial

* http://www.willusher.io/pages/sdl2/
* https://wiki.libsdl.org/Tutorials


# SDL_ttf

## Build on RPi2/3
```
mkdir -p build.arm
cd build.arm
../configure --prefix=/opt/rpi
make
sudo make install
```
