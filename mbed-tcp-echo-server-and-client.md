#### Steps to make a simple tcp echo server

1) create project
```
mkdir tcpecho
cd tcpecho
yotta init
```

2) enter project informations
```
Enter the module name: <tcpecho> tcpecho
Enter the initial version: <0.0.0> 
Is this an executable (instead of a re-usable library module)? <no> yes
Short description: Simple TCP Echo server code for study
Author:
What is the license for this project (Apache-2.0, ISC, MIT etc.)?  <Apache-2.0> 
```

3) set target
```
yotta target frdm-k64f-gcc
```

4) install modules
```
yotta install mbed-drivers
yotta install sockets
```

5) build emtpy
```
yotta build
```


6) create tcpecho.cpp

Good example:
https://github.com/ARMmbed/mbed-example-network/blob/master/test/echo-tcpserver/main.cpp

#### Internals

1) about Socket class
* https://docs.mbed.com/docs/mbed-client-guide/en/latest/api/classmbed_1_1Sockets_1_1v0_1_1Socket.html
* simple class hierarchy on top of document
 
2) Understanding TCPListener
* https://docs.mbed.com/docs/mbed-client-guide/en/latest/api/classmbed_1_1Sockets_1_1v0_1_1TCPListener.html

3) Understanding TCPStream
* https://docs.mbed.com/docs/mbed-client-guide/en/latest/api/classmbed_1_1Sockets_1_1v0_1_1TCPStream.html

#### Client

1) Client example
* https://github.com/ARMmbed/mbed-example-network/tree/master/test/helloworld-tcpclient
