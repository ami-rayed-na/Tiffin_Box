---
tags:
  - basic
  - docker
---
Docker is a tool that packages software so it can run in any computer. it is completely based on [[Containerization]]. 

### Why it was invented

Before Docker, deploying software was fragile. A program might depend on specific version of library, a particular operating system or file that only exists on developer computer. moving that to server or any other computer often broke something.

### History

Docker was created by Solomon Hyman and his team at a company called dotCloud (later this company changed name to Docker Inc) 2013. they don't create complete new thing. it was in linux system. Docker made it easier to use.

### Core concepts:

To understand fully we need to understand some concepts.

1. [[Docker Image]]: A docker Image is a read-only template, a snapshot of file system, instruction for how to run application. The best part is _Images are build in layers_.  
2. [[Container]]: Container is the running instance of an image. If docker image is a class then container is an object.
3. [[DockerFile]]: A DockerFile is a plain `.txt` file, which contains script that is a step by step instruction for building an image.
4. [[Docker Daemon]]: Docker daemon (`dockerd`) is the background process that actually does the work of building images, running containers, and managing networks and volumes.
5. [[Docker Compose]]: Docker allow one single application in one.. Docker Compose help to run them all multiple containers with a single `.yaml` file.