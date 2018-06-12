## Android Studio

Want to open multiple instances of Android Studio
- https://github.com/seanshpark/help/wiki/GIT-help

## Debugging

Log to LogCat
```cxx
#ifdef __ANDROID__
#include <android/log.h>
#endif 

...

__android_log_print(ANDROID_LOG_DEBUG, "sometag", "test int = %d", testInt);
```

Ref
- https://stackoverflow.com/questions/12159316/logging-values-of-variables-in-android-native-ndk