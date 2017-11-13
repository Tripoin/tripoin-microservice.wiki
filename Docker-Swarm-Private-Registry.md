# keterangan :
# swarm manager : host=s201403171-desktop.local, os=ubuntu
# swarm worker : host=s201403171, os=windows

# izinkan firewall di ubuntu/manager
> sudo ufw allow 22/tcp
> sudo ufw allow 2376/tcp
> sudo ufw allow 2377/tcp
> sudo ufw allow 7946/tcp
> sudo ufw allow 7946/udp
> sudo ufw allow 4789/udp
> sudo ufw allow 5000/tcp

# membuat SSL untuk swarm registry dari ubuntu path : /home/s201403171/.docker/machine/certs
> sudo nano /etc/ssl/openssl.cnf
# cari dan setelah variable [ v3_ca ] tulis dengan :
subjectAltName = IP:10.10.124.166,IP:192.168.0.112,IP:127.0.0.1
# atau
subjectAltName = DNS:s201403171-desktop.local,IP:127.0.0.1
# buat ssl di ubuntu
> openssl req -newkey rsa:4096 -nodes -sha256 \
  -keyout domain.key -x509 -days 365 \
  -out domain.crt