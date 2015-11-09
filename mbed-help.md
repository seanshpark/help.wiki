##### Where to begin

* http://yottadocs.mbed.com/#installing
* https://docs.mbed.com/docs/getting-started-mbed-os/en/latest/Full_Guide/app_on_yotta/


##### Some problem and solving while playing with Yotta 

* [Yotta setting inside firewall](https://github.com/seanshpark/help/wiki/mbed-setting-yotta)


##### building jerryscript on mbed

this is for temporary...

* prepare mbed and yotta
* get embedding-dev branch
* build...
```
cd jerryscript
git checkout embedding-dev
make -f ./embedding/mbedk64f/Makefile.mbedk64f clean
make -f ./embedding/mbedk64f/Makefile.mbedk64f
make -f ./embedding/mbedk64f/Makefile.mbedk64f yotta
```

* flash
```
cp build/frdm-k64f-gcc/source/mbedk64f.bin /media/(...)/MBED/.
```

* connect serial terminal and press RESET


##### Adding network

add `socket` module

```
cd jerryscript/embedding/mbedk64f
yotta install sockets

cd ../..
make -f ./embedding/mbedk64f/Makefile.mbedk64f yotta

```


##### Debug

In your project directory
```
$ yt debug (executable filename)
```
