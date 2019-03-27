## Android Studio

Want to open multiple instances of Android Studio
- https://github.com/seanshpark/help/wiki/GIT-help

## Resource Download
- https://developer.android.com/design/downloads/index.html

## Debugging

Log to LogCat
```cxx
#ifdef __ANDROID__
#include <android/log.h>
#endif 

...
__android_log_print(ANDROID_LOG_DEBUG, "sometag", "test int = %d", testInt);
...

```

Ref
- https://stackoverflow.com/questions/12159316/logging-values-of-variables-in-android-native-ndk

## Connect Android device with adb

Get this problem ?
```
$ adb shell
error: insufficient permissions for device: user in plugdev group; are your udev rules wrong?
See [http://developer.android.com/tools/device.html] for more information
```
Set this rule:
```
$ cat /etc/udev/rules.d/51-android.rules
SUBSYSTEM=="usb", ATTR{idVendor}=="04e8", MODE="0666", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"
```
`04e8` for Samsung
`18d1` for Google
