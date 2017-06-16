# Creating a Singularity image via Docker

## Creating a Docker image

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

## Convert Docker image to Singularity

The Singularity project provides a Docker image that automates the process of converting a Docker image to Singularity format. Unfortunately, the driver script needs some adjustment to work at the moment.

1. Grab the docker2singularity.sh script via `wget https://raw.githubusercontent.com/singularityware/docker2singularity/master/docker2singularity.sh`
2. Apply the following diff:
```diff --git a/docker2singularity.sh b/docker2singularity.sh
old mode 100644
new mode 100755
index 3cf8795..3d3ba76
--- a/docker2singularity.sh
+++ b/docker2singularity.sh
@@ -10,7 +10,7 @@
 # Currently ENTRYPOINTs and CMDs with commas in the arguments are not supported
 #
 # USAGE: docker2singularity.sh ubuntu:14.04
-set -o errexit
+#set -o errexit
 set -o nounset
 
 USAGE="Usage: docker2singularity [-m \"/mount_point1 /mount_point2\"] docker_image_name"
@@ -174,7 +174,7 @@ fi
 # making sure that any user can read and execute everything in the container
 echo "(7/9) Fixing permissions..."
 singularity exec --writable --contain $new_container_name /bin/sh -c "find /* -maxdepth 0 -not -path '/dev*' -not -path '/proc*' -not -path '/sys*' -exec chmod a+r -R '{}' \;"
-singularity exec --writable --contain $new_container_name /bin/sh -c "find /* (-type f -or -type d) -perm -u+x,o-x -not -path '/dev*' -not -path '/proc*' -not -path '/sys*' -exec chmod a+x '{}' \;"
+singularity exec --writable --contain $new_container_name /bin/sh -c "find /* \( -type f -or -type d \) -perm -u+x,o-x -not -path '/dev*' -not -path '/proc*' -not -path '/sys*' -exec chmod a+x '{}' \;"
 
 echo "(8/9) Stopping and removing the container..."
 docker stop $container_id
```
(This works around the fact that the `find` syntax used in the upstream script only works in BusyBox)

3. Run `docker2singularity.sh` inside the docker2singularity container:
```
docker run -v `pwd`:/run -v /var/run/docker.sock:/var/run/docker.sock -v OUTPUT_DIR:/output --privileged -t --rm --entrypoint /bin/bash singularityware/docker2singularity /run/docker2singularity.sh IMAGE_NAME:TAG
```
Here, `IMAGE_NAME:TAG` is the name of the image (e.g. ztf-pipeline:latest), and `OUTPUT_DIR` is the directory where you want the final singularity image to go. After the script exits, there will be a file in the output directory named e.g. `ztf-pipeline_latest-2017-06-16-1240eddf579c.img`.

## Using your image with Singularity

1. Copy the image to shared storage on the cluster you want to use.
2. Run a command in the image, e.g. `singularity exec ztf-pipeline_latest-2017-06-16-1240eddf579c.img python -V` to print out the Python version.

