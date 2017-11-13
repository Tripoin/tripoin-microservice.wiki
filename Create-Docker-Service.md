* ### Create Network with Driver Overlay (_Driver Network Docker Swarm_)
```
docker network create -d overlay isolated-overlay
```
* ### Create Service discovery-services on Swarm Manager
```
docker service create --detach=false --network isolated-overlay --name discovery-services-us --hostname discovery-services-us \
-e JAVA_OPTIONS='-Xmx256m' \
--publish mode=host,published=8761,target=8761 -e "SPRING_PROFILES_ACTIVE=us" --replicas 1 -t s201403171-desktop.local:5000/discovery-services
```
```
docker service create --detach=false --network isolated-overlay --name discovery-services-eu --hostname discovery-services-eu \
-e JAVA_OPTIONS='-Xmx256m' \
--publish mode=host,published=8762,target=8761 -e "SPRING_PROFILES_ACTIVE=eu" --replicas 1 -t s201403171-desktop.local:5000/discovery-services
```
```
docker service create --detach=false --network isolated-overlay --name discovery-services-id --hostname discovery-services-id \
-e JAVA_OPTIONS='-Xmx256m' \
--publish mode=host,published=8763,target=8761 -e "SPRING_PROFILES_ACTIVE=id" --replicas 1 -t s201403171-desktop.local:5000/discovery-services
```