### GCC-4.8

Visit [gcc-4-8-on-raspberry-pi-wheezy](https://somewideopenspace.wordpress.com/2014/02/28/gcc-4-8-on-raspberry-pi-wheezy/) to install GCC-4.8 from jessie.


### Remote debug with gdb

RPi should be also connected to network with IP address

#### run gdb server in RPi

```
gdbserver :1234 iotjs
```
where 1234 is listening port

#### run gdb in develop host(where source code exist)

run gdb
```
arm-none-eabi-gdb
```
in gdb,
```
symbol-file <target binary>
target remote <RPi IP:1234>
```
where `<target binary>` is which you are running in RPi

## SysGCC

Good link: http://wiki.igrebot.fr/index.php?title=Raspi_Cross_Toolchain

Uses Eclipse as IDE

### With Visual Studio
* reference: http://www.instructables.com/id/Compile-Using-GNU-GCC-from-Visual-Studio/?ALLSTEPS

1) Start a Makefile Project
* File > New > Project
* VisualC++ > General > Makefile Project
  * Build command line: build.bat
  * Clean commands: clean.bat
  * Clear Output input box

2) Project properties
* clean all `VC++ Directories` 
* NMake
   * delete `Preprocessor Definitions`
   * add to includes
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\include\c++\4.9
      * D:\SysGCC\Raspberry\lib\gcc\arm-linux-gnueabihf\4.9\include
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\sysroot\usr\include\arm-linux-gnueabihf
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\sysroot\usr\include
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\include\c++\4.9



