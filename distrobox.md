# Distrobox 🚀

> ⚠️ This guide was tested on Ubuntu 22.04 and 24.04.

Distrobox is a Docker extension that enables users to run various operating systems without rebooting the main system. The main reference page for distrobox is the [GitHub repository](https://github.com/89luca89/distrobox).

## How to install 🛠️
```bash
# Install Docker
sudo apt remove docker docker-engine docker.io containerd runc
sudo apt update && sudo apt install ca-certificates curl gnupg lsb-release
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee docker.list > /dev/null
sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

sudo groupadd docker
sudo usermod -aG docker $USER

# You have to perform a logout and a login.

docker run hello-world # Optional test to verify Docker is working

# Install distrobox
curl -s https://raw.githubusercontent.com/89luca89/distrobox/main/install | sudo sh

# Create the first container
distrobox create -i osrf/ros:jazzy-desktop -n jazzy --hostname jazzy # -n sets the container name, --hostname sets the host name
```

## Useful commands 📚
- Entering: `distrobox enter jazzy` allows entry into the container.
- Exiting: `exit` write this inside the container, and you will be back to the host machine.
- Stop: `distrobox stop jazzy` allows stopping the container.
- Remove: `distrobox rm jazzy` removes the container.
- List: `distrobox ls` shows the status of each container installed on the PC.
