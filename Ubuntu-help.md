## To disable ALT or Window key to show search menu
* http://askubuntu.com/questions/122209/how-do-i-modify-or-disable-the-huds-use-of-the-alt-key
  * Settings > Keyboard > Shortcuts > "Key to show the HUD" >> "BACKSPACE" to disable it
  * Search "compizconfig-settings-manager" in software center
    * Ubuntu Unity Plugin > "Key to show the menu bar while pressed" >> disable it
  * Reboot


## DNS settings
* edit /etc/resolvconf/resolv.conf.d/head file
* update resolve file
```
sudo resolvconf --enable-updates
sudo resolvconf -u
```
* check
```
nslookup
> server
```

## updatedb.mlocate
Running in my Linux... and makes my HDD busy...
* updatedb - update a database for mlocate 
* locate - find files by name
