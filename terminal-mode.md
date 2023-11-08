## Running a file in the container

To run a file in the container, add the command and it's arguments to the end of the `docker run` command:

```sh
docker run  <command> <arguments>
```

eg: To run a python script you created in your workspace directory in the container and then exit the container:

```sh
docker run --rm cogent3workshop python -m example.py
```

to run the container as an immediate terminal session that uses zsh as a shell and removes the container once the session is exited:

```sh
docker run -it --rm cogent3workshop /usr/bin/zsh
```
> Note: each of these will prevent the default run command of the container (starting a jupyter server) from running.

## Inside the Docker Container

Once inside the Docker container, you will be in the `/workspace` directory containing all the files that are in the directory in your host OS you were currently in when you ran the docker run command.  You can use the `cd` command to navigate to other directories in the container.  Note the workspace directory is mounted to your host OS's directory so any files you create there in the container will persist between container sessions.



