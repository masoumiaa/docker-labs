# Docker Labs - SRC - M1 - ESIG - 2026

Welcome to the Docker Labs series! This collection of 10 hands-on labs will guide you through the fundamentals of Docker containerization.

## Prerequisites

Before starting these labs, you should have:
- Basic knowledge of command line/terminal
- Understanding of basic operating system concepts
- A computer with administrator/sudo privileges
- At least 4GB of RAM and 20GB of free disk space

## Installation

### Windows

1. **Install Docker Desktop for Windows**
   - Download from: https://www.docker.com/products/docker-desktop
   - Run the installer
   - Restart your computer when prompted
   - Launch Docker Desktop from the Start menu

2. **Verify Installation**
   ```powershell
   docker --version
   docker run hello-world
   ```

### macOS

1. **Install Docker Desktop for Mac**
   - Download from: https://www.docker.com/products/docker-desktop
   - Open the .dmg file and drag Docker to Applications
   - Launch Docker from Applications
   - Grant necessary permissions

2. **Verify Installation**
   ```bash
   docker --version
   docker run hello-world
   ```

### Linux (Ubuntu/Debian)

1. **Update Package Index**
   ```bash
   sudo apt-get update
   ```

2. **Install Docker**
   ```bash
   sudo apt-get install docker.io -y
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

3. **Add User to Docker Group** (optional, to run without sudo)
   ```bash
   sudo usermod -aG docker $USER
   ```
   Log out and back in for changes to take effect.

4. **Verify Installation**
   ```bash
   docker --version
   docker run hello-world
   ```

## Lab Structure

Each lab folder contains:
- **README.md** - Lab instructions, objectives, and exercises
- **Additional files** - Configuration files or scripts as needed

## Labs Overview

1. **[Lab 01](lab01/README.md)** - Introduction to Docker & Basic Commands
2. **[Lab 02](lab02/README.md)** - Working with Docker Images
3. **[Lab 03](lab03/README.md)** - Running and Managing Containers
4. **[Lab 04](lab04/README.md)** - Container Networking Basics
5. **[Lab 05](lab05/README.md)** - Docker Volumes and Data Persistence
6. **[Lab 06](lab06/README.md)** - Building Custom Images with Dockerfile
7. **[Lab 07](lab07/README.md)** - Multi-stage Builds and Optimization
8. **[Lab 08](lab08/README.md)** - Docker Compose Basics
9. **[Lab 09](lab09/README.md)** - Environment Variables and Configuration
10. **[Lab 10](lab10/README.md)** - Container Logs and Debugging

## How to Use These Labs

1. Complete the labs in order (they build on each other)
2. Read the objectives and instructions carefully
3. Try the exercises on your own before looking at solutions
4. Experiment and explore beyond the exercises
5. Clean up resources after each lab to avoid conflicts

## Getting Help

- Docker Documentation: https://docs.docker.com/
- Docker Hub: https://hub.docker.com/
- Docker Community Forums: https://forums.docker.com/

## Tips for Success

- Always read error messages carefully
- Use `docker --help` and `docker <command> --help` for command reference
- Clean up containers and images regularly to save disk space
- Take notes and document your learning
- Practice makes perfect - repeat exercises if needed

## 👨‍🏫 Credits

Course Author: Dr. Amine SOUMIAA  
Program: Master SRC (M1)
Institution: ESGI – École Supérieure de Génie Informatique  
Website: https://www.esgi.fr/  

© 2026 – All rights reserved for academic use.

---

**Happy Learning! 🚀**
