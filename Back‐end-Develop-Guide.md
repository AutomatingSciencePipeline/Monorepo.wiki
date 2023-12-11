# Back-end Develop Guide

> TODO: put in general guidelines for back-end

### Docker Containers and Images
There are four docker containers (glados-backend, glados-frontend, glados-mongodb, glados-DEVONLY-mongodb-express) and four docker images (glados-project-app-backend, glados-project-app-frontend, mongo, mongo-express).

### DockerFile
Once you make changes to your DockerFile (which is backend.Dockerfile), you need to rebuild the docker image.

Locate to `MonoRepo/apps/backend` and execute this command:

`docker build -t glados-project-app-backend:latest -f backend.Dockerfile .`

Check if the images are up to date:
`docker images`

If you created a wrong image, if you want to remove an image:
`docker image rm (id of the image)`

### Accessing Docker Container
There are three ways to access the running docker container:

Let's say if you want to access glados-backend container, then we can execute one of the three commands below: 

`docker exec -it glados-backend //bin/bash`

`docker exec -it glados-backend sh`

`docker exec -it glados-backend //bin/sh`
