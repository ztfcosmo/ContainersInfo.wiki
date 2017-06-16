# Creating a Singularity image via Docker

## Creating a Docker image

### On your local machine

1. Install Docker on your local machine (e.g. https://docs.docker.com/docker-for-mac/install/)
2. Create a `Dockerfile`. This describes how to build the image. Here's a minimal example:
```
FROM ubuntu:17.10

RUN apt-get update
RUN apt-get install -y python python-pip python-ipython wget git
```
The `FROM` line specifies the base image, and every `RUN` line adds another layer.

3. Build the image with `docker-build -t "IMAGE_NAME:TAG" .`
4. Wait while Docker downloads the base layer and executes your `RUN` directives to fill the container.
5. Verify that the image exists with `docker images`. Example output looks like this:
```
[jakob@znb34:docker/docker2singularity]$ docker images                                                             (06-16 15:16)
REPOSITORY                           TAG                 IMAGE ID            CREATED             SIZE
ztf-pipeline                         base                6eaf54603e36        19 minutes ago      519 MB
```

### On DockerHub

DockerHub can automatically build images from Dockerfiles pushed to GitHub repositories. For example, commits pushed to [docker-images/ubuntu-python3](https://github.com/ztfcosmo/docker-images/tree/master/ubuntu-python3) cause [jvansanten/ubuntu-python3](https://hub.docker.com/r/jvansanten/ubuntu-python3/) to rebuild.

## Convert Docker image to Singularity


The Singularity project provides a Docker image that automates the process of converting a Docker image to Singularity format. Run it e.g. like this for a local image:
```
docker run -v /var/run/docker.sock:/var/run/docker.sock -v OUTPUT_DIR:/output --privileged -t --rm singularityware/docker2singularity IMAGE_NAME:TAG
```
Here, `IMAGE_NAME:TAG` is the name of the image (e.g. ztf-pipeline:latest), and `OUTPUT_DIR` is the directory where you want the final singularity image to go. After the script exits, there will be a file in the output directory named e.g. `ztf-pipeline_latest-2017-06-16-1240eddf579c.img`.

For an image from DockerHub, replace `IMAGE_NAME:TAG` with a `USERNAME/REPOSITORY:TAG`, e.g. `jvansanten/ubuntu-python3:latest`. At some point we should create a group account on DockerHub to consolidate these automated builds.

## Using your image with Singularity

1. Copy the image to shared storage on the cluster you want to use.
2. Run a command in the image, e.g. `singularity exec ztf-pipeline_latest-2017-06-16-1240eddf579c.img python -V` to print out the Python version.
