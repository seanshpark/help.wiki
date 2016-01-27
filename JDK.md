## JDK on Ubuntu 14.04

1, Download JDK from oracle site
* maybe http://www.oracle.com/technetwork/java/javase/downloads/index.html

2, extract files

3, create folder to place
```
sudo mkdir /usr/lib/jvm
```

4, move to, for example
```
sudo mv jdk1.8.0_71 /usr/lib/jvm/.
cd /usr/lib/jvm
sudo ln -s jdk1.8.0_71 jdk
```

5, add environments
```
sudo vi /etc/profile.d/jdk-oracle.sh
```
and add
```
export J2SDKDIR=/usr/lib/jvm/jdk
export J2REDIR=/usr/lib/jvm/jdk/jre
export PATH=$PATH:/usr/lib/jvm/jdk/bin:/usr/lib/jvm/jdk/db/bin:/usr/lib/jvm/jdk/jre/bin
export JAVA_HOME=/usr/lib/jvm/jdk
export DERBY_HOME=/usr/lib/jvm/jdk/db
```

6, logout and login again

reference
* http://askubuntu.com/questions/521145/how-to-install-oracle-java-on-ubuntu-14-04