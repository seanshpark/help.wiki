Check
1)
```
https://www.myget.org/F/dotnet-buildtools/FindPackagesById()?id='Microsoft.DotNet.BuildTools'
```
2) 
```
corefx/Tools/dotnetcli/bin/dotnet restore ./project.json \
--packages ./packages/ \
--source https://www.myget.org/F/dotnet-buildtools/
```

### CI
* http://dotnet-ci.cloudapp.net/job/dotnet_coreclr/job/master/