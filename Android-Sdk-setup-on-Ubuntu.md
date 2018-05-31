Install to `$HOME/Android/Sdk`
- NDK from  https://developer.android.com/ndk/downloads
   - r14b for Tensorflow Bazel. Higher version won't work.
   - unzip as `$HOME/Android/Sdk/android-ndk-r14b`
- Sdk from https://dl.google.com/android/repository/sdk-tools-linux-3859397.zip
   - there will be `tools`

Setup
```
cd tools
./android update sdk
```
Should look like this
```
~/Android/Sdk$ ll

android-ndk-r14b/
android-ndk-r17/
drwxrwxr-x  7 maxwell maxwell      4096 May 31 15:07 emulator/
.knownPackages
licenses/
patcher/
platform-tools/
tools/
```

Create two files in `$HOME/.android` folder
`repositories.cfg`
```
### User Sources for Android SDK Manager
#Mon Dec 18 13:36:58 KST 2017
count=0
```
`sites-settings.cfg`
```
### Sites Settings for Android SDK Manager
#Mon Dec 18 13:29:34 KST 2017
@name@https\://dl-ssl.google.com/android/repository/glass/addon.xml=Glass Development Kit, Google Inc.
@name@https\://dl-ssl.google.com/android/repository/sys-img/android-wear/sys-img.xml=Android Wear System Images
@name@http\://dl-ssl.google.com/android/repository/addon.xml=Google Inc.
@version@=1
@name@http\://dl-ssl.google.com/android/repository/sys-img/google_apis/sys-img.xml=Google API add-on System Images
@name@https\://dl-ssl.google.com/android/repository/sys-img/android/sys-img.xml=Android System Images
@name@https\://dl-ssl.google.com/android/repository/extras/intel/addon.xml=Intel HAXM
@name@http\://dl-ssl.google.com/android/repository/sys-img/android/sys-img.xml=Android System Images
@name@https\://dl-ssl.google.com/android/repository/sys-img/google_apis/sys-img.xml=Google API add-on System Images
@name@http\://dl-ssl.google.com/android/repository/glass/addon.xml=Glass Development Kit, Google Inc.
@name@http\://dl-ssl.google.com/android/repository/extras/intel/addon.xml=Intel HAXM
@name@http\://dl-ssl.google.com/android/repository/sys-img/android-wear/sys-img.xml=Android Wear System Images
@name@https\://dl-ssl.google.com/android/repository/repository-10.xml=Android Repository
@name@http\://dl-ssl.google.com/android/repository/sys-img/google_apis_playstore/sys-img.xml=Google API with Playstore System Images
@name@http\://dl-ssl.google.com/android/repository/sys-img/android-tv/sys-img.xml=Android TV System Images
@name@https\://dl-ssl.google.com/android/repository/addon.xml=Google Inc.
@name@https\://dl-ssl.google.com/android/repository/sys-img/android-tv/sys-img.xml=Android TV System Images
@name@http\://no.source=Local Packages
```

Install packages
```
cd bin
./sdkmanager --install "build-tools;25.0.2" "ndk-bundle" "platform-tools" "platforms;android-25"
```
