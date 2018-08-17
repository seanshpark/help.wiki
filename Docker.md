# Basic

Build with `Dockerfile`

```
cat Dockerfile | docker build -t myimage -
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

# Reference
- https://docs.docker.com/engine/reference/commandline/run
- https://vsupalov.com/cache-docker-build-dependencies-without-volume-mounting/