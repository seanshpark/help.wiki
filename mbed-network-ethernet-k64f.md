With FRDM-K64F board, Ethernet is available.

#### Enable socket 

You need `socket` module install
```
yotta install socket
```

#### Interfaces


##### EthernetInterface

https://developer.mbed.org/handbook/Ethernet-Interface

* Init ethernet with DHCP or Static IP, Netmask an Gateway.

##### TCPStream

* use sockets/TCPStream.h
```
class TCPStream: public TCPAsynch
```

* stack type
```
typedef enum {
    SOCKET_STACK_UNINIT = 0,
    SOCKET_STACK_LWIP_IPV4,
    SOCKET_STACK_LWIP_IPV6,
    SOCKET_STACK_RESERVED,
    SOCKET_STACK_NANOSTACK_IPV6,
    SOCKET_STACK_PICOTCP,
    SOCKET_STACK_MAX,
} socket_stack_t;
```

* TCPAsynch is derived from Socket
```
class TCPAsynch: public Socket 
```

##### Socket

`namespace` is `mbed::Sockets::v0`

