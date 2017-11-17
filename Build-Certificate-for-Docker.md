#
> 1. swarm manager : host=s201403171-desktop.local, ip=10.10.124.169, ethernet=enp3s0, os=Ubuntu 16.04 LTS<br/>
> 2. swarm worker : host=s201403171, os=Windows 10 Pro
#
* ### Create SSL on : /home/s201403171/.docker/machine/certs
```
sudo nano /etc/ssl/openssl.cnf
```
Find variable [ v3_ca ] :
```
[ v3_ca ]<br/>
subjectAltName = IP:10.10.124.166,IP:192.168.0.112,IP:127.0.0.1<br/>
#or<br/>
[ v3_ca ]<br/>
subjectAltName = DNS:s201403171-desktop.local,IP:127.0.0.1<br/>
```
![openssl.cnf](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled.png)
<br/>execute command :<br/>
```
openssl req -newkey rsa:4096 -nodes -sha256 \
  -keyout domain.key -x509 -days 365 \
  -out domain.crt
```
![openssl](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled1.png)
* ### Update Certificates in Ubuntu
```
sudo mkdir -p /etc/docker/certs.d/s201403171-desktop.local:5000
sudo cp domain.crt /etc/docker/certs.d/s201403171-desktop.local:5000/ca.crt
sudo cp domain.key /usr/local/share/ca-certificates
sudo cp domain.crt /usr/local/share/ca-certificates
sudo update-ca-certificates --fresh
sudo service docker restart
```
* ### Update Certificates in Windows
_Optional if using hostname.local_
> edit C:\Windows\System32\drivers\etc\hosts
```
127.0.0.1		localhost			#localhost
10.10.124.166		s201403171-desktop.local	#s201403171 LAN enp4s0
10.10.124.169		s201403171-desktop.local	#s201403171 LAN enp3s0
192.168.0.112		s201403171-desktop.local	#s201403171 wifi
```
> mkdir C:\ProgramData\Docker\certs.d\s201403171-desktop.local5000<br/>
> copy file domain.crt to C:\ProgramData\Docker\certs.d\s201403171-desktop.local5000\ca.crt<br/>

Open Docker Settings > Daemon > Click Basic to Advanced
```
{
  "registry-mirrors": [],
  "insecure-registries": [
    "s201403171-desktop.local:5000"
  ],
  "debug": true,
  "experimental": true
}
```
Restart docker