### Images

We have Docker images published into:
- https://hub.docker.com/u/everco
- https://github.com/orgs/ever-co/packages

To build such images on each release (push to `master` branch), we are using relevant [Github Action](https://github.com/ever-co/ever/blob/develop/.github/workflows/docker-build-publish.yml).

### Using local images

Run `docker-compose up -d --build` to build the Docker images and run in detached mode(`-d`).

### Using latest images from GitHub Releases

Run `docker-compose -f docker-compose.demo.yaml up -d` to use the latest image from GitHub. You may have to run `docker-compose -f docker-compose.demo.yaml pull` to update your images.

### Build & Run Containers manually

To build API (from the root of mono-repo):

```
docker build . -t ever-api -f .deploy/api/Dockerfile
```

To run API:

```
docker run -p 127.0.0.1:5500:5500/tcp ever-api
```

### Check Docker Image

```
docker run --rm -it --entrypoint=sh name-of-image
```

For example:

```
docker run --rm -it --entrypoint=sh ghcr.io/ever-co/ever-api
```

To just run the same image without specifying entrypoint:

```
docker run --rm -it ghcr.io/ever-co/ever-api
```

### Configuration Notes

Currently, you need to setup a `.env` file containing all the necessary environment variables. You can use the existing `.env.template`.
Set up `.env` using `cp .env.template .env`.
