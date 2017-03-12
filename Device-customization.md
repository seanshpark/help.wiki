## Galaxy Tab S2 8"

First...
- Enable Debug mode
- Connect with your PC

### Custom DPI

cd to adb
```
cd C:\Program Files (x86)\Android\android-sdk\platform-tools
```

Get current
```
(in command prompt)
adb shell dumpsys display | grep mBaseDisplayInfo
```
TabS2 is `320` for 8"
- Setting DPI x1.5 is nice.(x2.0 is big and all build-in programs goes much ugly)
- Keyboard layout is broken
- Camera won't work. It stops.

단기Tab is `160`
- default: 800 x 1280, density 160 (188x189) dpi

To Change
```
(in command prompt)
adb shell

(in android)
wm density 480
reboot
```

단기tab: Home will abnormally quit.
1. launcher browser (chrome)
2. change dpi
   ```
   wm density 240
   ```
3. don't quit the browser

Reference
- http://android.stackexchange.com/questions/44480/a-way-to-get-the-current-resolution-size-and-dpi-from-the-command-line-terminal
- https://forum.xda-developers.com/galaxy-s7/how-to/guide-how-to-change-dpi-root-t3335596


 