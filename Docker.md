# Downloading needed files

Note that using the pipeline with Docker only works for Linux systems.

## Required Software

Download and install the Docker software from the respective website: https://www.docker.com/

## Example Images

You can download a running example Docker image here: https://github.com/RUB-Bioinf/HT-PropagatedNeuriteSkeletonization/releases

Make sure to edit the image to include your own user credentials!
If you do not do that, you may get permission conflicts.

# Running a Docker Image

We recommend to use a provided example docker image and build on it from there!
The first step is streamlining your build process.
To do this, use this guide to set up a `run.sh`.
Once created, use the terminal to navigate to the directory you saved the file in.
Run the file using `$ \. run.sh`

## run.sh

If you want to compile and run the pipeline directly from docker and GitHub, create `run.sh` with these contents:

```
docker build . --no-cache --pull --progress tty --force-rm --tag compskel:1.0 && docker run -v </path/to/your/input/directory>:/HT-NeuriteDurixSkSkeletonization/ressources -v </path/to/your/output/directory>:/HT-NeuriteDurixSkSkeletonization/output compskel:1.0
```

Note, how this is all a single line input.

***

Make sure to replace all pointy brackets with your own folder paths

# Data Structure within the Docker

Sometimes the data structure within the Docker can be a bit confusing.
Use this guide to get an overview on how the docker operates: **TBA**.

# Docker Tools

* ```docker system prune```
Removes dangling docker images and clears the cache.
Use this if you run into troubles when running the docker file.

* ```docker ps -a```
Displays all the running docker tasks. See the last column for the automatically generated name of your docker task.
You can remove that task with `docker stop` and `docker remove`.
Read up on the docker documentation on your own on how to do this.

Make sure you have permission to run these commands.