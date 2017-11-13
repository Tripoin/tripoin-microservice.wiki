#
> 1. swarm manager : host=s201403171-desktop.local, ip=10.10.124.169, ethernet=enp3s0, os=Ubuntu 16.04 LTS<br/>
> 2. swarm worker : host=s201403171, os=Windows 10 Pro
#
* ### Init Swarm Manager on Ubuntu Host
```
docker swarm init --advertise-addr 10.10.124.169
```
or<br/>

![dockerswarm](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled2.png)
* ### Join Swarm Worker on Windows Host
```
docker swarm join --token SWMTKN-1-45k6u7wzvqw6ogz62geaj77wxfn1z7uihx83xmvvkyp6v7d9vd-cqpf1vtnnrxmfktgllcnzg24k 10.10.124.169:2377
```
![dockerswarm](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled3.png)

* ### Docker Swarm on Portainer
![dockerswarmportainer](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled4.png)
```
docker run --restart unless-stopped -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v /opt/portainer:/data portainer/portainer
```