In general, you will need to have the ability to install software! We know that this is becomingly increasingly rare due to security restrictions.  

Our strategy for dealing with this is to encourage cogent3 users and developers to use isolated containers for their work.  This means that you can install whatever you want in your container, and it will not affect your host machine.  We will be using [Docker](https://www.docker.com) for this workshop.  You may still require help from your IT department to install the docker host on your machine, but once that is done, you will be able to install whatever you want in your container.

Docker is a container technology that is available for all major operating systems.  It is essentially a light weight version of linux isolated from your host OS.  We provide a docker configuration file that will build a container with all the software you need for the workshop.  

Docker workflow
---------------
```mermaid
graph LR
  subgraph t["`Configuration`"]
  a[install docker host]
  b[create DockerFile]
  c["`docker *build* -f DockerFile .`"]
  end
  subgraph u["`Use`"]
    d["`docker *run* image`"]
    e[browse container remotely]
    f[Edit code inside container]
    g["`docker *stop*`"]
    h(("docker --rm 
    (remove)"))
    i[(loads workspace from the host OS)]
    j[(writes workspace to the host OS)]
  end
  a-->b-->c
  t---->u
  i-->e
  i-->f
  e-->j
  f-->j
  d-->i
  j-->g
  g-->h
```

## Configuring your environment

Get your IT department to install [Docker Desktop](https://www.docker.com/products/docker-desktop) and [VS Code](https://code.visualstudio.com/download).

### Installing docker 

<details>
<summary><strong>Installing Docker on macOS</strong></summary>

### System Requirements:

- Mac hardware must be a 2010 or newer model.
- macOS must be version 10.14 or newer.
- VirtualBox prior to version 4.3.30 must not be installed.

### Installing Docker on macOS:

MacOS users have 2 options for hosting docker containers, **Docker Desktop for Mac**, and **Colima**.  Docker Desktop for Mac is the most common option, but Colima is a lighter weight container host that does not require a hypervisor.  

<details><summary>Docker Desktop for Mac installation instructions</summary> 

---

1. **Download Docker Desktop for Mac**:
   Navigate to [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac/) and click on "Get Docker".

2. **Install Docker**:
   - Open the downloaded `.dmg` file.
   - Drag and drop the Docker.app into the Applications folder.  This may require **Administrator** privileges.
   - Double-click Docker.app to start Docker.

3. **Verify Installation**:
   - Click on the Docker icon in the top right menu bar.
   - Select "About Docker" to check that you have the latest version.

---
</details>

<details><summary>Colima installation instructions</summary> 

---

### Installing Colima on macOS:

1. **Install Colima using Homebrew**:
   
   `brew install colima`

2. **Initialize Colima with the Docker runtime**:
   
   `colima start --runtime docker`

3. **Verify that Colima is running**:
   
   `colima status`

With Colima installed and running, you can now use Docker commands as you normally would. Colima will handle the container runtime on macOS.

> **Note**: Ensure you have Homebrew installed on your Mac before proceeding with the Colima installation. If not, you can install Homebrew by following the instructions at [brew.sh](https://brew.sh/).

---

</details>

> **Note**: Ensure you have the necessary permissions to install applications on your Mac. If prompted, enter your macOS user password to allow installations.

</details>


<details>
<summary><strong>Installing Docker on Windows</strong></summary>

### System Requirements:

- **Windows 10 64-bit**: Pro, Enterprise, or Education (Build 16299 or later). Hyper-V and Containers Windows features must be enabled for Docker Desktop.
- **Windows 11**: Docker Desktop now supports Windows 11.
- **WSL 2 backend**: Recommended for Docker on Windows. Requires Windows 10 Version 1903 or higher with Build 18362 or higher.

### Installing Docker:

1. **Enable Hyper-V**: Before installing Docker Desktop, ensure Hyper-V is enabled. Use PowerShell as an **Administrator** and run the following command:
   `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

2. **Download Docker Desktop**: Visit the [Docker Desktop for Windows download page](https://www.docker.com/products/docker-desktop).

3. **Install Docker Desktop**: Follow the on-screen instructions in the installer. Docker will start automatically after installation.  This will require **Administrator** privileges.

4. **Switch to WSL 2 (recommended)**: Docker Desktop defaults to Hyper-V. To use the WSL 2 backend, ensure WSL 2 is set up. Then, in Docker settings under "General", enable "Use the WSL 2 based engine".

> **Note**: If you're using an older version of Windows or Windows 10 Home, you might need to use "Docker Toolbox" instead of Docker Desktop. However, Docker Desktop is the recommended version for newer systems, as it provides a more integrated and user-friendly experience.
</details>
<details>
<summary><strong>Installing Docker on Linux</strong></summary>

### System Requirements:

- A 64-bit version of one of these Linux distributions:
  - Ubuntu (Bionic 18.04 or newer)
  - Debian (Stretch or newer)
  - CentOS (7 or newer)
  - Fedora (30 or newer)

### Installing Docker on Linux:

1. **Update your package manager**:
   `sudo apt-get update`

2. **Install required packages**:
   `sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`

3. **Add Docker's GPG key**:
   `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

4. **Add Docker's APT repository**:
   `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

5. **Update your package manager again**:
   `sudo apt-get update`

6. **Install Docker**:
   `sudo apt-get install docker-ce`

7. **Start Docker and enable it to start on boot**:
   `sudo systemctl start docker`
   `sudo systemctl enable docker`

> Note: On Linux, the Docker daemon binds to a Unix socket instead of a TCP port. By default, that Unix socket is owned by the user root and other users can access it with sudo. For a non-root user to run Docker commands without sudo, the user must be added to the **docker** group.

To add a user to the **docker** group:
```sh
sudo usermod -aG docker <username>
```

> **Note**: The above instructions are tailored for Ubuntu-based distributions. If you're using a different Linux distribution, you might need to adjust package manager commands accordingly (e.g., `yum` for CentOS or `dnf` for Fedora).
</details>

### Installing VS Code

<details>
<summary><strong>Installing VS Code on macOS</strong></summary>

### System Requirements:

- macOS 10.10 or newer.

### Installing Visual Studio Code on macOS:

1. **Download Visual Studio Code for Mac**:
   Navigate to [VS Code for Mac](https://code.visualstudio.com/docs/?dv=osx) and click on "Download for Mac".

2. **Install Visual Studio Code**:
   - Open the downloaded `.zip` file.
   - Drag and drop the Visual Studio Code.app into the Applications folder.

3. **Open Visual Studio Code**:
   - Navigate to your Applications folder and open Visual Studio Code.
   - Optionally, drag the app icon to your dock for easier access in the future.

4. **Install Essential Extensions**: Once installed, consider adding the following VS Code extensions:
   - [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
   - [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
   - [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

> **Note**: Ensure you have the necessary permissions to install applications on your Mac. If prompted, enter your macOS user password to allow installations.

</details>


<details>
<summary><strong>Installing VS Code on Windows</strong></summary>

### System Requirements:
- **Windows**: Windows 7 (with .NET Framework 4.5.2), 8/8.1, or 10.

### Installing Visual Studio Code:

1. **Download VS Code**: Visit the [VS Code download page](https://code.visualstudio.com/download).

2. **Install VS Code**: Follow the on-screen instructions in the installer.

3. **Install Essential Extensions**: Once installed, consider adding the following VS Code extensions:
   - [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
   - [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
   - [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

</details>
<details>
<summary><strong>Installing VS Code on Linux</strong></summary>

### System Requirements:

- Most modern Linux distributions are supported.


### Installing Visual Studio Code on Linux:

1. **Update your package manager**:
   `sudo apt update`

2. **Install required packages**:
   `sudo apt install software-properties-common apt-transport-https wget`

3. **Import Microsoft's GPG key**:
   `wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -`

4. **Enable the Visual Studio Code repository**:
   `sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"`

5. **Install Visual Studio Code**:
  
   ```sh
   sudo apt update
   ```
   ```sh
   sudo apt install code
   ```

3. **Install Essential Extensions**: Once installed, consider adding the following VS Code extensions:
   - [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
   - [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
   - [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

> **Note**: The above instructions are tailored for Ubuntu-based distributions. If you're using a different Linux distribution, you might need to adjust package manager commands accordingly (e.g., `yum` for CentOS or `dnf` for Fedora).
</details>


# Using docker

## screen cast on how to use docker

The following screen cast is on how to build a docker image for cogent3 on your machine, run it, and check your setup is correct, and you are ready for the workshop.

https://github.com/cogent3/Cogent3Workshop/assets/1835007/20e7ad50-d3aa-4c03-b0d8-5451ab6e1951

## Detailed instructions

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


## Connecting to a running container using VS Code 

1. Click the button in the bottom left corner of the VS Code window that says `><` and select `Remote-Containers: Attach to Running Container...` 
![Attach to running container](https://github.com/cogent3/Cogent3Workshop/assets/1835007/d41fa260-14ef-4186-bd85-5c32c09cbafe)

1. Select the container you want to attach to from the list of running containers.
1. VS Code will open a new window with the container attached.  You can now edit files in the container using VS Code.

### Editing a jupyter notebook in the container

1. In the attached VS Code instance, you can either create a new Jupyter notebook by right-clicking in the Explorer, selecting New File, and giving it a .ipynb extension, or you can open an existing .ipynb file from the /workspace directory
![Editing a notebook in a container](https://github.com/cogent3/Cogent3Workshop/assets/1835007/99817029-8806-4d5b-a2bb-5cc7e668f7e5)
2. Note: your default directory will be the /workspace directory in the container, which will be mounted to the current director (when you ran the docker run command) in your host OS.  Any files you create in the container will persist between container sessions.
2. The Jupyter extension in VS Code provides an interactive interface similar to the classic Jupyter web interface. You can add cells, run code, visualize outputs, and more.

### using the ZSH shell in VS Code's terminal

ZSH is a more descriptive shell for working with the terminal.  To use it in VS Code, open a terminal in VS Code using the command ctrl-` and then type `zsh` and press enter.  You can then use the terminal as you normally would.

You can also choose a new ZSH shell in the terminal drop down.

You can also tell VS Code that you want to default to ZSH shells when you open a new terminal by clicking on the preferences cog icon, selecting settings and modifying the `Terminal > Integrated > Default Profile: Linux` setting to `zsh`.

![ZSH shell in VS Code](https://github.com/cogent3/Cogent3Workshop/assets/1835007/96d0dbce-bea0-4ba7-8f99-08b992167da8)

## Naming containers

By default containers are given random names, like `condescending_tesla`.  To explicitly name a container, add the following argument to the `docker run` command:

```sh
--name <container_name>
```

when referring to a container using docker command, you can use either the container ID or the container name.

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

## References

- [Docker Documentation](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

