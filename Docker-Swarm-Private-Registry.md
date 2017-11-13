* ### Update Certificates in Ubuntu
```
sudo mkdir -p /etc/docker/certs.d/s201403171-desktop.local:5000
sudo cp domain.crt /etc/docker/certs.d/s201403171-desktop.local:5000/ca.crt
sudo cp domain.key /etc/docker/certs.d/s201403171-desktop.local:5000/ca.key
sudo cp domain.key /usr/local/share/ca-certificates
sudo cp domain.crt /usr/local/share/ca-certificates
sudo update-ca-certificates
sudo service docker restart
```
* ### Update Certificates in Windows
> mkdir C:\ProgramData\Docker\certs.d\s201403171-desktop.local5000<br/>
> copy file domain.crt ke C:\ProgramData\Docker\certs.d\s201403171-desktop.local5000\ca.crt<br/>
> copy file domain.key ke C:\ProgramData\Docker\certs.d\s201403171-desktop.local5000\ca.key

Open Docker Settings > Daemon > Switch Basic to Advanced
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