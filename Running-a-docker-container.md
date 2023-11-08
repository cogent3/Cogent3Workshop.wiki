## Running the Docker Container

To start a Docker container using the image you just built, run the following command in a linux terminal (eg: from the terminal in VS Code):

```sh
docker run -it --rm -p 8888:8888 -v ${PWD}:/workspace cogent3workshop
```

You can also run this natively in your OS if you use an absolute path for the workspace directory.  For example, on Windows, you could use the following command:

```sh
docker run -it --rm -p 8888:8888 -v C:\Users\username\Documents\cogent3workshop\:/workspace cogent3workshop
```

on a Mac, you could use the following command:

```sh
docker run -it --rm -p 8888:8888 -v /Users/username/Documents/cogent3workshop/:/workspace cogent3workshop
```

This command does the following:

- `run`: Runs a jupyter server in a new container
- `-it`: Allocates an interactive terminal.  If you stop the jupyter server with ctrl-c, the container will exit.
- `--rm`: Automatically removes the container when it exits.
- `-p 8888:8888`: Maps port 8888 on the host to port 8888 in the container to allow access to the jupyter server from your host OS.
- `-v ${PWD}docker\workspace\:/workspace`: Mounts the root of your current directory on the host to `/workspace` in the container
- `cogent3workshop`: The name of the image we just built

## Connecting to the jupyter server from the host OS

You can connect to the jupyter server from your host OS by browsing to [localhost:8888](localhost:8888).  You will need to enter the token displayed in the terminal when you started the container.

It will be in a line that looks like this
`http://127.0.0.1:8888/tree?token=c9f817e64deb48b776ae74e6df6caede88a1a6e714448a23`

Copy the token, then paste it into the jupyter server login page, and click `Log in`.

## Creating a test notebook

You can create a test notebook in the container by clicking the `New` button in the top right corner of the jupyter server page and selecting `Python 3`.  This will create a new notebook in the `/workspace` directory in the container.  You can then test that you can connect to cogent3 and quesy it's version using the commands below:

```python
import cogent3
cogent3.__version__
```

![Jupyter Notebook from the browser](https://github.com/cogent3/Cogent3Workshop/assets/1835007/80178242-bf13-475e-b699-b312d7807a3c)

## Naming containers

By default containers are given random names, like `condescending_tesla`.  To explicitly name a container, add the following argument to the `docker run` command:

```sh
--name <container_name>
```

When referring to a container using docker command, you can use either the container ID or the container name.

## Stopping the container 

To stop the container, press ctrl-c in the terminal where you started the container.  If you no longer have the terminal open, you can stop the container using the following commands:

Find the container ID using the following command:

```sh
docker ps -all
```

This will list all running/stopped containers.  Find the container ID for the container you want to stop.  

Then, run the following command to stop the container:

```sh
docker stop <container_id>
```

## Restarting the container 

To restart the container if you have stopped it, run the following command:

```sh
docker start <container_id>
```

