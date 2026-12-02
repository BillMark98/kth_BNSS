
```bash
 docker run --rm --net mynet123 --ip 192.168.1.131 --name my-rad-test -p1812-1813:1812-1813/udp radius-test -X
 ```

# attempt 2

 ```bash
 docker run --rm -v $PWD/vpn-data:/etc/openvpn myownvpn ovpn_genconfig -u udp://192.168.1.3:1194
 ```

 ```bash
 docker run --rm -v $PWD/vpn-data:/etc/openvpn -it myownvpn ovpn_initpki nopass
 ```

create client
 ```bash
 docker run -v $PWD/vpn-data:/etc/openvpn --rm -it myownvpn  easyrsa build-client-full client_t nopass

 ```

copy client 
```bash
docker run -v $PWD/vpn-data:/etc/openvpn --rm myownvpn ovpn_getclient client_t > client_t.ovpn
```


# attempt 3


 ```bash
 docker run --rm -v $PWD:/etc/openvpn kylemanna/openvpn ovpn_genconfig -u udp://192.168.1.3:1194
 ```

 ```bash
 docker run --rm -v $PWD:/etc/openvpn -it kylemanna/openvpn ovpn_initpki
 ```

create client
 ```bash
 docker run -v $PWD:/etc/openvpn --rm -it kylemanna/openvpn 
 easyrsa build-client-full client_t nopass

 ```

copy client 
```bash
docker run -v $PWD:/etc/openvpn --rm kylemanna/openvpn ovpn_getclient client_t > client_t.ovpn
```


