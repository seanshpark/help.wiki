## Adjusting

#### Flip Mouse wheel
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\HID\...\Device Parameters
```
Change `FlipFlopWheel` value from 0 to 1

#### Desktop Color to custom solid
```
C:\Windows\System32\control.exe /name Microsoft.Personalization /page pageWallpaper
```

#### Change keyboard type

* ControlPanel > Language > (click language) > Option > Change Type
* Use 101 key type 1 for RealForce

#### Caps to Control
* http://superuser.com/questions/949385/map-capslock-to-control-in-windows-10#949533
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layout]
"Scancode Map"=hex:00,00,00,00,00,00,00,00,02,00,00,00,1d,00,3a,00,00,00,00,00
```

#### CPU heating problem with "Antimalware Service Executable"
```
C:\Program Files\Windows Defender\MsMpEng.exe
```
Add to ControlPanel > Update > Windows Defender > Exception

#### TEMP environment

For SSD, Change TEMP and TMP environment variable for User and System

Control Panel > Advanced System > Environment
