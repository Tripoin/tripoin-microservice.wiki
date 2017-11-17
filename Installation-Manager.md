#
> 1. swarm manager : host=s201403171-desktop.local, ip=10.10.124.169, ethernet=enp3s0, os=Ubuntu 16.04 LTS<br/>
> 2. swarm worker : host=s201403171, os=Windows 10 Pro
#
* ### Enable Firewall Ubuntu/manager
```
sudo ufw allow 22/tcp<br/>
sudo ufw allow 2376/tcp<br/>
sudo ufw allow 2377/tcp<br/>
sudo ufw allow 7946/tcp<br/>
sudo ufw allow 7946/udp<br/>
sudo ufw allow 4789/udp<br/>
sudo ufw allow 5000/tcp
```