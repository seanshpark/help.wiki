Eclipse is a fine tool for remote debugging in Linux when your are experienced with VS

## Steps

1) Create a C/C++ project

2) Select Debug Configurations

3) In "Debug Configurations" dialog, Add C/C++ Remote Application item

4) Select Project to your project

5) C/C++ Application to your application name (not with the path)

6) Click on "Disable auto Build" radio button on "Build..."

7) Connection > "New"

7-1) Set "Host" and "User" values

7-2) Set RSA or password

8) Click Properties > set remote workplace location to your remote exectution path

9) Set "Remote Absolute File Path for C/C++ Application"

10) Empty "Commands to execute..."

11) Uncheck "Skip download to target path"

12) In Arguments path,

12-1) Add program arguments

12-2) Set Working directory

13) In Debugger, Add to "Shared Libraries"

14) In Source, Add "Source Lookup Path"


## Debugging .NET Core, corerun

* Seems to fail while loading some managed DLL
   * Need to change execution folder
   * you can add `cd (somefolder)` in `.bashrc` file need to find a way to set in eclipse
   * login shell has `-c {0}` but what is this {0} ?
