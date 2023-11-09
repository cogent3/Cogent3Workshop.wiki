## Configuring your environment

Get your IT department to install [Docker Desktop](https://www.docker.com/products/docker-desktop) and [VS Code](https://code.visualstudio.com/download).

Note: Docker desktop is free for small businesses, personal use, education and non-commercial open source projects.  If you are a large business, you will need to purchase a license.

You will be asked if you want to create a free account at Docker Hub (https://hub.docker.com/).  This is optional.  You will only need to create a dockerHub account if you want to share docker images you have built on dockerHub.  You will not need a dockerHub account for this workshop.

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
   Navigate to [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac/) and chose which "Docker Desktop for Mac" based on whether your device is using Apple silicon or Intel chips.

2. **Install Docker**:
   - Open the downloaded `.dmg` file.
   - Drag and drop the Docker.app into the Applications folder.  This may require **Administrator** privileges.
   - Double-click Docker.app to start Docker.

3. Note you do not need to sign in to Docker Hub to use Docker Desktop.  You can click on "Skip for now" to skip this step.  A dockerHub account is not necessary for this workshop.  You can create one later if you ever want to publish docker images on dockerHub.

4. **Verify Installation**:
   - On the status bar at the bottom of the DockerDesktop window is you should see a version (eg: 4.24.2 is the current latest windows version) .
   - If you click on the version number you will be taken to the "software updates" section of the settings screen.  Alternately you can click on the settings icon at the top right of the main window and then "software updates".  From this screen you can check if you require any updates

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
- Requires administrator access to install
- Docker Desktop can be run without administrator privileges, provided the user account is a member of the `docker-users` group.


### Installing Docker:

1. **Enable Hyper-V**: Before installing Docker Desktop, ensure Hyper-V is enabled. Use PowerShell as an **Administrator** and run the following command:
   `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

2. **Download Docker Desktop**: Visit the [Install Docker Desktop for Windows page](https://docs.docker.com/desktop/install/windows-install/) and click on the button for **Docker Desktop for Windows** to download the installation.

3. **Run the installer**.  Installation requires elevated privaledges, so you should see the UAC prompt unless you rand the installer as an administrator.  

4. **Install Docker Desktop**: Follow the on-screen instructions in the installer. Docker will start automatically after installation.  This will require **Administrator** privileges.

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

You will need to log out and log back in for this to take effect.

> **Note**: The above instructions are tailored for Ubuntu-based distributions. If you're using a different Linux distribution, you might need to adjust package manager commands accordingly (e.g., `yum` for CentOS or `dnf` for Fedora).
</details>

### Verifying that docker is running

You can do a quick test to see if docker is running by typing the following command in a terminal window:

```sh
docker run hello-world
```

NB: If you are using linux and you get a permission error, you may need to run this command with sudo:

```sh
sudo docker run hello-world
```

This command will download a small docker image (called hello-world) and run it.

If docker is running, you should see something like this:

```sh
$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:88ec0acaa3ec199d3b7eaf73588f4518c25f9d34f58ce9a0df68429c5af48e8d
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```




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

