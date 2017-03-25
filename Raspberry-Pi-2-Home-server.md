# Setting home server with Raspberry Pi 2

## Install OSMC

Follow
- https://osmc.tv/download/
- http://www.averagemanvsraspberrypi.com/2015/10/install-osmc-on-a-usb-stick.html
- https://osmc.tv/wiki/general/usernames-and-passwords/

And...
- Set DHCP server
- Check IP Address
- Enable SSH

Settings

- Copy malgul ttf files to to
    - /usr/share/kodi/media/Fonts
    - /usr/share/fonts/truetype/malgul
- Settings > Player > Language
    - Change items in `Subtitles`


## Basic stuffs

```
sudo apt-get install vim samba ufw
```
After installing vim, you may need to reboot. Default vi is from busybox.


add hosts to `/etc/hosts`

## Web Server

```
sudo apt-get install apache2 mysql-server
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-mysql
```

Follow this site, but use above install package names.
- https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04

/var/www/html/info.php
```
<?php
phpinfo();
?>
```
```
PHP Version 5.6.30-0+deb8u1
```
### phpMyAdmin

- https://www.question-defense.com/tools/phpmyadmin-blowfish-secret-generator

### enable "<?" with "<?php"

```
sudo vi /etc/php5/apache2/php.ini
```
turn on
```
short_open_tag = On
```

restart
```
sudo systemctl restart apache2
```

## Samba Server

https://github.com/seanshpark/help/wiki/New-Ubuntu#samba

