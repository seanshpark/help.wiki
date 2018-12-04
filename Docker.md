# Install

Follow https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository

# Basic

Build with `Dockerfile`

```
cat Dockerfile | docker build -t myimage -
```

Build with `Dockerfile` not using cache

```
cat Dockerfile | docker build --no-cache -t myimage -
```

Run with image
```
docker run -it -v /volumeHost:/volumeDocker myimage bash
```

## Commands

- `docker images`
- `docker images -a`
- `docker images -f "dangling=true"`
- `docker ps -a`
- `docker rm container_id`
- `docker rmi image_id`

## Proxy
https://docs.docker.com/v1.13/engine/admin/systemd/#http-proxy

# Query

```
docker.someservice.com/v2/_catalog
docker.someservice.com/v2/_catalog?n=100
docker.someservice.com/v2/_catalog?n=100&last=100
```

```
docker.someservice.com/v2/star/(name)/tags/list
```

# Problem solving

Disable `debconf` warnings:
```
ENV DEBIAN_FRONTEND=noninteractive
```
- https://github.com/jessfraz/dockerfiles/issues/12


# Reference
- https://docs.docker.com/engine/reference/commandline/run
- https://vsupalov.com/cache-docker-build-dependencies-without-volume-mounting/
