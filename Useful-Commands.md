
**Pull an Image:** docker pull  inginx:1.23
 
**List Images:** docker images
 
**Run an Image:** docker run inginx:1.23
 
**List Running Images:** docker ps
 
**Run in detached mode:** docker run -d inginx:1.23
 
**Get container logs:** docker logs "CONTAINER_ID"
 
**Stop Container:** docker stop "CONTAINER_ID"
 
**Local Port Bind/Forward:** docker run -d -p 9000:80 inginx:1.23 It's should be available[ http://localhost:9000](http://localhost:9000/)
 
**Get all containers:** docker ps -a or docker ps --all
 
**Start stopped container:** docker start "CONTAINER_ID"/"CONTAINER_NAME"
 
**Create/Run container with name:** docker run --name my-test-container -d -p 9000:80 inginx:1.23
 
**Get container logs with name:** docker logs  my-test-container

**Delete all containers:** docker system prune

**Execute additional command in container:** docker exec -it CONTAINER_ID COMMAND

**Open Shell inside a container:** docker exec -it CONTAINER_ID sh

**Build an new Image:** docker build . (Make sure you are inside project root directory )

**Build a image with tag:** docker build -t YOUR_DOCKER_ID/PROJECT_NAME:TAG_ID .