# Docker Go Application

This project contains a simple Go application that prints "Full Cycle Rocks!!".

The optimization techniques used (multi-stage build, scratch base image, static linking with CGO_ENABLED=0) ensure the minimal size requirement is met.

## Docker Image

The image is published on Docker Hub: [nicksonendlich/fc-docker-golang](https://hub.docker.com/r/nicksonendlich/fc-docker-golang)

## Run the Application

To run the application, use the following command:

```bash
docker run nicksonendlich/fc-docker-golang
```