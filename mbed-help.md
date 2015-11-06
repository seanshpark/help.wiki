##### Where to begin

* http://yottadocs.mbed.com/#installing
* https://docs.mbed.com/docs/getting-started-mbed-os/en/latest/Full_Guide/app_on_yotta/


##### Some problem and solving while playing with Yotta 

* [Yotta setting inside firewall](https://github.com/seanshpark/help/wiki/mbed-setting-yotta)


##### building jerryscript on mbed

this is for temporary...

* prepare mbed and yotta
* get seanshpark/jerryscript mbed-try branch
* build...
```
make -f Makefile.mbedk64f
cd embedding/mbedk64f
yotta build
```
* flash
```
cp build/frdm-k64f-gcc/source/mbedk64f.bin /media/(...)/MBED/.
```
* connect serial terminal and press RESET

##### Debug

In your project directory
```
$ yt debug (executable filename)
```
