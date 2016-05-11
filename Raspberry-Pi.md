### Setup

Need to set DNS nameserver IP at `/etc/resolv.conf` file if DHCP is updating to a wrong server

```
nameserver (some server)
nameserver (more server)
nameserver 8.8.8.8
```

packages...
```
sudo apt-get install vim dnsutils build-essential nfs-common libunwind8-dev
```

* `dnsutils` is missing for raspbian `jessie` 2015-11 version

### Useful Links

* http://www.elinux.org/RPI_vcgencmd_usage

View running frequency (http://raspberrypi.stackexchange.com/questions/1219/how-do-i-determine-the-current-mhz)
```
sudo cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_max_freq
sudo cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_min_freq
sudo cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
```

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

### SysGCC

Good link: http://wiki.igrebot.fr/index.php?title=Raspi_Cross_Toolchain

Uses Eclipse as IDE

#### With Visual Studio 2015
* reference: http://www.instructables.com/id/Compile-Using-GNU-GCC-from-Visual-Studio/?ALLSTEPS

1) Start a Makefile Project
* File > New > Project
* VisualC++ > General > Makefile Project
  * `Build command line`: build.bat
  * `Clean commands`: clean.bat
  * Clear `Output` edit box

2) Project properties
* clean all `VC++ Directories` 
* `NMake`
   * delete `Preprocessor Definitions`
   * add to includes
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\include\c++\4.9
      * D:\SysGCC\Raspberry\lib\gcc\arm-linux-gnueabihf\4.9\include
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\sysroot\usr\include\arm-linux-gnueabihf
      * D:\SysGCC\Raspberry\arm-linux-gnueabihf\sysroot\usr\include

3) Add Source
* Project right click > Add > New Item > C++ File(.cpp)
* Main.cpp
```
#include <stdio.h>

int main()
{
  printf("Hello Pi from windows.\n");
  return(0);
}
```

4) Add batch files
* build.bat
```
set sources=*.cpp
set executable=Main
set pscp_exe="(path of pscp.exe from putty)"
set putty_key="(file path of private key generated with puttygen)"

PATH=D:\SysGCC\Raspberry\arm-linux-gnueabihf\bin:$PATH
PATH=D:\SysGCC\Raspberry\bin:$PATH

D:\SysGCC\Raspberry\bin\arm-linux-gnueabihf-gcc-4.9.exe -Wall -O3 %sources% -o %executable%

%pscp_exe% -i %putty_key% %executable% pi@(raspberry pi address):/home/pi/VS/.
```
* need to save public key to `~/.ssh/authorized_keys` file

5) save as project template
...

### DNS update fix

http://askubuntu.com/questions/690511/how-to-change-dns-in-ubuntu-15-10