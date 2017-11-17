* ### Create Docker Registry as a Container
```
docker run --restart unless-stopped -d --name registry -p 5000:5000 --network isolated-bridge \
 --mount=type=bind,src=/home/s201403171/.docker/machine/certs,dst=/certs \
 -e REGISTRY_HTTP_ADDR=0.0.0.0:5000 \
 -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
 -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
 registry:latest
```
run test :
```
curl https://s201403171-desktop.local:5000/v2/_catalog
```
response :
```
{"repositories":[]}
```
* ### Build and Push Images Sample
```
docker build -f Dockerfile -t s201403171-desktop.local:5000/discovery-services .
```
![Images](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled7.png)
```
docker push s201403171-desktop.local:5000/discovery-services
```
![DockerPush](https://raw.githubusercontent.com/Tripoin/tripoin-microservice/master/tripoin-resources/tripoin-images/Untitled6.png)

run test :
```
curl https://s201403171-desktop.local:5000/v2/_catalog
```
response :
```
{"repositories":["discovery-services"]}
```