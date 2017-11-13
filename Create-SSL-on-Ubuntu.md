#
> 1. swarm manager : host=s201403171-desktop.local, os=Ubuntu 16.04 LTS<br/>
> 2. swarm worker : host=s201403171, os=Windows 10 Pro
#
* ### Enable Firewall Ubuntu/manager
> sudo ufw allow 22/tcp<br/>
> sudo ufw allow 2376/tcp<br/>
> sudo ufw allow 2377/tcp<br/>
> sudo ufw allow 7946/tcp<br/>
> sudo ufw allow 7946/udp<br/>
> sudo ufw allow 4789/udp<br/>
> sudo ufw allow 5000/tcp
* ### Create SSL on : /home/s201403171/.docker/machine/certs
> sudo nano /etc/ssl/openssl.cnf

Find variable [ v3_ca ] :
> [ v3_ca ]<br/>
> subjectAltName = IP:10.10.124.166,IP:192.168.0.112,IP:127.0.0.1<br/>
> #or<br/>
> [ v3_ca ]<br/>
> subjectAltName = DNS:s201403171-desktop.local,IP:127.0.0.1<br/>

![openssl.cnf](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled.png)

execute command :<br/>
> openssl req -newkey rsa:4096 -nodes -sha256 \
  -keyout domain.key -x509 -days 365 \
  -out domain.crt

![openssl.cnf](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled1.png)