<strong>Installing Docker using Colima on macOS</strong>

On macOS, there's an alternative to Docker Desktop called **Colima**. Colima provides a lightweight Docker-compatible environment on macOS without the need for a hypervisor.

### Installing Colima on macOS:

1. **Install Colima using Homebrew**:
   
   `brew install colima`

2. **Initialize Colima with the Docker runtime**:
   
   `colima start --runtime docker`

3. **Verify that Colima is running**:
   
   `colima status`

With Colima installed and running, you can now use Docker commands as you normally would. Colima will handle the container runtime on macOS.

> **Note**: Ensure you have Homebrew installed on your Mac before proceeding with the Colima installation. If not, you can install Homebrew by following the instructions at [brew.sh](https://brew.sh/).
