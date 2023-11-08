## Building a Docker image

To begin ensure the docker daemon is running on your host OS.
`docker info` should return information about your docker installation.

Clone the cogent3workshop repository to your local machine, and make sure that the cogent3workshop/docker subdirectory contains the `DockerFile` configuration file.

## DockerFile Contents

This container downloads and installs the following dependencies:

- Python3 (latest shipping version)
- Cogent3 (latest shipping version)
- ZSH (a more descriptive linux shell)
- OhMyZSH (a framework for managing ZSH configuration)

The container also makes a directory `/workspace`` for all files that you will be working on (that will persist between container sessions) and starts a jupyter server in that directory.

Note the container also sets up a virtual environment `c3workshop` that will give you an isolated python environment, and the .vscode directory contains `settings.json` to ensure that VS code uses only virtual environments to interpret jupyter notebooks. 

## Building the Docker Image

To build the Docker image, navigate to the root of the repository and run the following command to build a docker image named `cogent3workshop` using the Dockerfile in the `docker` directory:

```sh
docker build --tag cogent3workshop -f docker/DockerFile .
```

It should take around 90s to build the image.  You can check that the image was built successfully by running the following command:

```sh 
docker images cogent3workshop
```

## Cleaning Up

To remove the Docker image you created, first find the image ID using:

```sh
docker images
```

Then, remove the image using:

```sh
docker rmi <image_id>
```

Replace `<IMAGE_ID>` with the ID of the image you want to remove.