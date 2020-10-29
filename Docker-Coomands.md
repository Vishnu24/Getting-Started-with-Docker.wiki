Docker Commands

**docker pull in28min/todo-rest-api-h2:1.0.0.RELEASE**
Pull the docker image from docekr registry

This will create docker container.
1. **docker run -d -p 80:80 docker/getting-started**

You'll notice a few flags being used. Here's some more info on them:

-* d - run the container in detached mode (in the background)
* -p 80:80 - map port 80 of the host to port 80 in the container
* docker/getting-started - the image to use

docker ls : to list container in linux on window use ps.

**>docker images**
* REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
* docker/getting-started     latest              1f32459ef038        3 months ago        26.8MB
* in28min/todo-rest-api-h2   1.0.0.RELEASE       f8049a029560        16 months ago       143MB

**Docekr Tag**

* G:\Docker Projects>docker tag in28min/todo-rest-api-h2:1.0.0.RELEASE in28min/todo-rest-api-h2:latest
* G:\Docker Projects>docker images
* REPOSITORY                 TAG                 IMAGE ID            CREATED             SIZE
* docker/getting-started     latest              1f32459ef038        3 months ago        26.8MB
* in28min/todo-rest-api-h2   1.0.0.RELEASE       f8049a029560        16 months ago       143MB
* in28min/todo-rest-api-h2   latest              f8049a029560        16 months ago       143MB

docker search mySql : to search image on docker hub.
docker image history <imageID> : to get history of image creation
docker image inspect <iamgeId> : for image information
docekr image remove <imageId>  : remove iamge from local


Docker container run\pause\unpause\stop\kill
docekr container prune : will clean up all container not running
QA
* Docker network bridge ?
* what is docker Official image for some repo ?
* difference b/w kill and stop command of container.
*Use of --restart=always param
