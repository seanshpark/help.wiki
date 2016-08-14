Playing with ESP8266...

* [Build environment setting](https://github.com/seanshpark/help/wiki/ESP8266-build-environment-setting)
* [Build JerryScript on ESP8266](https://github.com/seanshpark/help/wiki/ESP8266-JerryScript)
* [About ESP flashing tool](https://github.com/themadinventor/esptool/)

While playing with ESP8266...
* WiFi is somewhat unstable. It keeps disconnected to the AP when in station mode.
* Need more try-and-error with tcp APIs. It gets unstable when sending continuous packets.

How-To
* use `minicom`, 115200-N-8-1
```
sudo minicom --device /dev/ttyUSB0
```
* `ENTER + CTRL-J` to Feed the command. Single `ENTER` won't work.

##### Reference
* There's a [great book](http://neilkolban.com/tech/esp8266/) to read and it's free.
* Reference documents: http://bbs.espressif.com/viewtopic.php?f=51&t=1024
* https://room-15.github.io/blog/2015/03/26/esp8266-at-command-reference/
