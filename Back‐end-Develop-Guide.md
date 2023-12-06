# Back-end Develop Guide

> TODO: put in general guidelines for back-end

### Docker Containers and Images
REPOSITORY                    TAG       IMAGE ID       CREATED         SIZE
glados-project-app-backend    latest    e3b07f6bce69   42 hours ago    1.17GB
glados-project-app-frontend   latest    218a04d63a77   8 weeks ago     1.96GB
mongo                         latest    5acb2131d51f   4 days ago      757MB
mongo-express                 latest    2d2fb2cabc8f   2 years ago     136MB

### DockerFile
Once you make changes to your DockerFile (which is backend.Dockerfile), you need to rebuild the docker image.

Locate to `MonoRepo/apps/backend` and execute this command:
`docker build -t glados-backend:latest -f backend.Dockerfile .`

Check if the images are up to date:
`docker images`

### Accessing Docker Container
There are three ways to access the running docker container:

Let's say if you want to access glados-backend container, then we can execute one of the three commands below: 

`docker exec -it glados-backend //bin/bash`

`docker exec -it glados-backend sh`

`docker exec -it glados-backend //bin/sh`
