Home

* [Building, Debugging, and Testing on Unix.md](https://github.com/dotnet/roslyn/blob/master/docs/contributing/Building%2C%20Debugging%2C%20and%20Testing%20on%20Unix.md)
* Related issue: https://github.com/dotnet/cli/issues/2018

## Problem In Ubuntu 16.04
```
Failed to initialize CoreCLR, HRESULT: 0x80131500
```

To solve...

```
sudo apt-get install liblldb-3.6-dev
```

some help: http://www.donovanbrown.com/post/2016/05/29/Installing-NET-Core-RC2-on-Ubuntu-1604
```
wget http://security.ubuntu.com/ubuntu/pool/main/i/icu/libicu52_52.1-8ubuntu0.2_amd64.deb
sudo dpkg -i libicu52_52.1-8ubuntu0.2_amd64.deb
```




