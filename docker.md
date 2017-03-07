
#Docker
 
##Rechercher une image
`docker search cassandra`
	
##Download image
`docker pull`

##List images in local repo:	
`docker images`
	
##Supprimer une image
`docker rmi <image-id  || image-name>`

##Monter un container (instance d'image docker): 
* `docker-compose up -d (fichier par defaut docker-compose.yml)`
* `docker-compose -f cassandra.yml up -d`
* `docker run -p 8777:8080 -p 8888:8001 -e KIE_DEMO=false -d --name jbpm-workbench jboss/jbpm-workbench-showcase:6.4.0.Final`
* `docker run -P -d --name jbpm-workbench jboss/jbpm-workbench-showcase:6.4.0.Final`
* `docker run -d -e INITIAL_PASS=admin -t -i -p 8443:8443 --name alfresco-demo pdubois/docker-alfresco:v5.2.e`
	
##Supprimer un container
`docker rm <container id  || container-name>`
	
##Start / logs / stop
* `docker start <container-id  || container-name>`	
* `docker stop <container-id  || container-name>`
* `docker logs <container-id  || container-name>`
	
##tail
`docker logs --follow <container-id  || container-name>`
	
##Lier les container
`docker run --name myadmin --net=cnpdocker_default -d --link bpm-mysql:db -p 8080:80 phpmyadmin/phpmyadmin`

##Toutes les caracteristiques du container:
`docker inspect <container-id  || container-name>`
		
##Liste de tous les containers: 
* `docker ps -a`
* `docker ps -a --format "table {{.ID}}\t{{.Status}}\t{{.Names}}"`
	
##Liste des containers up: 
	`docker ps`
	
## [Windows] créer une machine vituel linux docker
* `docker-machine create -d virtualbox --engine-env HTTP_PROXY=http://user:pass@10.192.23.2:3128 default`
* `docker-machine start default`
* `docker-machine env default`

##[Windows] se connecter sur la machine docker
`docker-machine ssh [vm-name]`
	
##[Windows] se connecter au container
`winpty docker exec -it <container-id> bash`
	
##[Windows] Config proxy docker:
* access VM: `docker-machine ssh default`
* config: `sudo vi /var/lib/boot2docker/profile`
	* export HTTP_PROXY=
