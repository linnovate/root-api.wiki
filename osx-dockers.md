1. Download docker prerequisites...
1. Install default machine for daemon to run  
   ```
docker-machine create --driver virtualbox default
```
1. To reload shell with docker env   
   ```
eval $(docker-machine env default)            
```
1. To access instance by bash
docker exec  -it  d910391b401a  bash     
