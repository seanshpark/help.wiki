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
- `docker images -f "dangling=true"
- `docker ps -a`
- `docker rm container_id`
- `docker rmi image_id`

# Reference
- https://docs.docker.com/engine/reference/commandline/run