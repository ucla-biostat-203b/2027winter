# Instructions for building your own Docker image

Remember to change to your own DockerHub user name and repo name in the following instructions.

Add or remove Ubuntu packages in `ubuntu_pkgs.txt`.

Add or remove Python packages in `python_pkgs.txt`.

Add or remove R packages in `r_pkgs.txt`.

Add or remove Julia packages in `julia_pkgs.txt`.

## Build images for amd64 and arm64 platforms

Depending on your computer, either build image for `amd64`/`x86_64` architecture (e.g., Intel/AMD):
```bash
docker build -f Dockerfile.amd64 --platform linux/amd64 --provenance false --tag huazhou/ucla-biostat-203b-2027w-amd64 .
```
or build image for `arm64`/`aarch64` architecture (e.g., Apple M1/M2/M3):
```bash
docker build -f Dockerfile.arm64 --platform linux/arm64 --provenance false --tag huazhou/ucla-biostat-203b-2027w-arm64 .
```

Be patient. The initial build process may take a while (up to 1 hour on my laptop).

For a local build, use the tag `huazhou/ucla-biostat-203b-2027w` without the architecture suffix so it matches `docker-compose.yml`. You can then skip to [Run image](#run-image).

## Push images

Push images to Docker Hub (`amd64` architecture):
```bash
docker push huazhou/ucla-biostat-203b-2027w-amd64
```
or (`arm64` architecture):
```bash
docker push huazhou/ucla-biostat-203b-2027w-arm64
```

## Create multi-arch image (optional)

```bash
docker buildx imagetools create -t huazhou/ucla-biostat-203b-2027w:latest \
    huazhou/ucla-biostat-203b-2027w-amd64 \
    huazhou/ucla-biostat-203b-2027w-arm64
```

Push multi-arch image to Docker Hub:
```bash
docker push huazhou/ucla-biostat-203b-2027w
```

## Run image

From the `Docker` directory, create a local `.env` file. Add a line in the form `RSTUDIO_PASSWORD=your-password`, replacing the example with a unique password. Git ignores this file. You can also export `RSTUDIO_PASSWORD` in your shell.

The course folder is mounted at `/home/rstudio/203b-lecture`. To use your own homework or MIMIC directory, put the mounts you need in `Docker/docker-compose.override.yml`. Git ignores this file too. For example, replace the paths in this local copy with your own.

```yaml
services:
  rstudio:
    volumes:
      - "/path/to/homework:/home/rstudio/203b-hw"
      - "/path/to/mimic:/home/rstudio/mimic:ro"
```

```bash
docker compose up
```

Open <http://localhost:8787> and sign in as `rstudio` with the password you set. Keep your personal SSH keys and Git configuration on the host.

## References

<https://stackoverflow.com/questions/75521775/buildx-docker-image-claims-to-be-a-manifest-list>
