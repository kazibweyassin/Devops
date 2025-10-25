# Docker Commands Reference

## Container Management

### Running Containers
```bash
# Run a container
docker run <image>

# Run container in detached mode
docker run -d <image>

# Run container with a name
docker run --name <container-name> <image>

# Run container with port mapping
docker run -p <host-port>:<container-port> <image>

# Run container with environment variable
docker run -e <VAR>=<value> <image>

# Run container with network
docker run --network <network-name> <image>

# Run interactive container with terminal
docker run -it <image> /bin/bash

# Run container with volume mount
docker run -v <host-path>:<container-path> <image>

# Complete example
docker run -d --name myapp -p 8080:80 -e PORT=8080 --network mynet nginx
```

### Listing Containers
```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List container IDs only
docker ps -q
```

### Starting/Stopping Containers
```bash
# Stop a running container
docker stop <container-id-or-name>

# Start a stopped container
docker start <container-id-or-name>

# Restart a container
docker restart <container-id-or-name>

# Pause a container
docker pause <container-id-or-name>

# Unpause a container
docker unpause <container-id-or-name>

# Kill a container (force stop)
docker kill <container-id-or-name>
```

### Removing Containers
```bash
# Remove a stopped container
docker rm <container-id-or-name>

# Force remove a running container
docker rm -f <container-id-or-name>

# Remove all stopped containers
docker container prune

# Remove all containers (stopped and running)
docker rm -f $(docker ps -aq)
```

### Container Information
```bash
# View container logs
docker logs <container-id-or-name>

# Follow container logs (live)
docker logs -f <container-id-or-name>

# View last N lines of logs
docker logs --tail 100 <container-id-or-name>

# Inspect container details
docker inspect <container-id-or-name>

# View container resource usage
docker stats <container-id-or-name>

# View running processes in container
docker top <container-id-or-name>

# View container port mappings
docker port <container-id-or-name>
```

### Executing Commands in Containers
```bash
# Execute command in running container
docker exec <container-id-or-name> <command>

# Start interactive shell in container
docker exec -it <container-id-or-name> /bin/bash
docker exec -it <container-id-or-name> /bin/sh

# Execute command as specific user
docker exec -u <user> <container-id-or-name> <command>

# Git Bash workaround (Windows)
docker exec -it <container-id> //bin/sh
winpty docker exec -it <container-id> /bin/sh
MSYS_NO_PATHCONV=1 docker exec -it <container-id> /bin/sh
```

### Copying Files
```bash
# Copy from container to host
docker cp <container-id>:<container-path> <host-path>

# Copy from host to container
docker cp <host-path> <container-id>:<container-path>

# Example
docker cp mycontainer:/var/log/app.log ./logs/
```

## Image Management

### Building Images
```bash
# Build image from Dockerfile
docker build .

# Build with tag
docker build -t <image-name>:<tag> .

# Build with specific Dockerfile
docker build -f <dockerfile-name> -t <image-name> .

# Build with build arguments
docker build --build-arg <VAR>=<value> -t <image-name> .

# Build without cache
docker build --no-cache -t <image-name> .

# Examples
docker build -t myapp:latest .
docker build -f Dockerfile.py -t bookbot .
docker build -t username/goserver:v1.0 .
```

### Listing Images
```bash
# List all images
docker images

# List images with specific name
docker images <image-name>

# List image IDs only
docker images -q

# List all images including intermediate
docker images -a
```

### Tagging Images
```bash
# Tag an image
docker tag <source-image> <target-image>:<tag>

# Examples
docker tag myapp:latest myapp:v1.0
docker tag goserver username/goserver:latest
```

### Pulling/Pushing Images
```bash
# Pull image from registry
docker pull <image-name>:<tag>

# Pull specific version
docker pull nginx:1.21

# Push image to registry
docker push <image-name>:<tag>

# Login to Docker Hub
docker login

# Login to private registry
docker login <registry-url>

# Logout
docker logout
```

### Removing Images
```bash
# Remove an image
docker image rm <image-id-or-name>
docker rmi <image-id-or-name>

# Force remove image
docker rmi -f <image-id-or-name>

# Remove unused images
docker image prune

# Remove all images
docker rmi $(docker images -q)

# Remove dangling images
docker image prune -a
```

### Image Information
```bash
# Inspect image details
docker inspect <image-name>

# View image history
docker history <image-name>

# Show image layers
docker history --no-trunc <image-name>
```

## Network Management

### Listing Networks
```bash
# List all networks
docker network ls

# List network IDs only
docker network ls -q
```

### Creating Networks
```bash
# Create a network
docker network create <network-name>

# Create with specific driver
docker network create --driver bridge <network-name>

# Create with subnet
docker network create --subnet=172.18.0.0/16 <network-name>
```

### Network Information
```bash
# Inspect network details
docker network inspect <network-name>

# View containers on a network
docker network inspect <network-name> | grep -i container
```

### Connecting/Disconnecting Containers
```bash
# Connect container to network
docker network connect <network-name> <container-name>

# Disconnect container from network
docker network disconnect <network-name> <container-name>
```

### Removing Networks
```bash
# Remove a network
docker network rm <network-name>

# Remove unused networks
docker network prune

# Remove all networks
docker network rm $(docker network ls -q)
```

## Volume Management

### Listing Volumes
```bash
# List all volumes
docker volume ls

# List volume names only
docker volume ls -q
```

### Creating Volumes
```bash
# Create a volume
docker volume create <volume-name>

# Create with specific driver
docker volume create --driver local <volume-name>
```

### Volume Information
```bash
# Inspect volume details
docker volume inspect <volume-name>
```

### Removing Volumes
```bash
# Remove a volume
docker volume rm <volume-name>

# Remove unused volumes
docker volume prune

# Remove all volumes
docker volume rm $(docker volume ls -q)
```

### Using Volumes
```bash
# Run container with named volume
docker run -v <volume-name>:<container-path> <image>

# Run container with bind mount
docker run -v <host-path>:<container-path> <image>

# Run with read-only volume
docker run -v <volume-name>:<container-path>:ro <image>
```

## Docker Compose

### Basic Commands
```bash
# Start services
docker-compose up

# Start in detached mode
docker-compose up -d

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# View running services
docker-compose ps

# View logs
docker-compose logs

# Follow logs
docker-compose logs -f

# View logs for specific service
docker-compose logs <service-name>
```

### Service Management
```bash
# Start a service
docker-compose start <service-name>

# Stop a service
docker-compose stop <service-name>

# Restart a service
docker-compose restart <service-name>

# Build services
docker-compose build

# Build without cache
docker-compose build --no-cache

# Pull service images
docker-compose pull
```

### Executing Commands
```bash
# Execute command in service
docker-compose exec <service-name> <command>

# Run one-off command
docker-compose run <service-name> <command>

# Example
docker-compose exec web bash
```

## System Commands

### System Information
```bash
# Show Docker version
docker version

# Show Docker system info
docker info

# Show disk usage
docker system df

# Show detailed disk usage
docker system df -v
```

### Cleaning Up
```bash
# Remove all unused data
docker system prune

# Remove all unused data including volumes
docker system prune -a --volumes

# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused networks
docker network prune

# Remove unused volumes
docker volume prune
```

### Docker Events
```bash
# Show real-time events
docker events

# Show events since specific time
docker events --since '2024-01-01'

# Filter events
docker events --filter 'type=container'
```

## Registry and Repository

### Docker Hub
```bash
# Login to Docker Hub
docker login

# Logout from Docker Hub
docker logout

# Search for images
docker search <term>

# Pull image
docker pull <username>/<repository>:<tag>

# Push image
docker push <username>/<repository>:<tag>
```

### Private Registry
```bash
# Tag for private registry
docker tag <image> <registry-url>/<image>:<tag>

# Push to private registry
docker push <registry-url>/<image>:<tag>

# Pull from private registry
docker pull <registry-url>/<image>:<tag>
```

## Dockerfile Commands

### Common Instructions
```dockerfile
# Base image
FROM <image>:<tag>

# Set working directory
WORKDIR /app

# Copy files
COPY <src> <dest>
ADD <src> <dest>

# Run commands during build
RUN <command>

# Set environment variables
ENV <key>=<value>

# Expose ports
EXPOSE <port>

# Set default command
CMD ["executable", "param1", "param2"]

# Set entrypoint
ENTRYPOINT ["executable", "param1"]

# Create volume mount point
VOLUME ["/data"]

# Set user
USER <username>

# Add metadata
LABEL key="value"

# Build arguments
ARG <name>=<default>
```

### Example Dockerfiles
```dockerfile
# Go Application
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -o main .

FROM alpine:latest
COPY --from=builder /app/main /bin/main
ENV PORT=8080
CMD ["/bin/main"]

# Python Application
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]

# Node.js Application
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

## Troubleshooting Commands

### Debugging
```bash
# View container logs
docker logs <container-id>

# Follow logs in real-time
docker logs -f <container-id>

# Check container processes
docker top <container-id>

# Inspect container
docker inspect <container-id>

# Check container resource usage
docker stats <container-id>

# Access container shell
docker exec -it <container-id> /bin/bash
```

### Common Issues
```bash
# Port already in use - find process
netstat -ano | findstr :<port>     # Windows
lsof -i :<port>                    # Linux/Mac

# Container won't stop
docker kill <container-id>

# Remove all containers and images
docker rm -f $(docker ps -aq)
docker rmi -f $(docker images -q)

# Reset Docker (nuclear option)
docker system prune -a --volumes
```

## Advanced Commands

### Multi-stage Builds
```dockerfile
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o app

FROM alpine:latest
COPY --from=builder /app/app /bin/app
CMD ["/bin/app"]
```

### Health Checks
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost/ || exit 1
```

### Docker BuildKit
```bash
# Enable BuildKit
export DOCKER_BUILDKIT=1

# Build with BuildKit
docker build --progress=plain -t myapp .
```

### Limiting Resources
```bash
# Limit memory
docker run -m 512m <image>

# Limit CPU
docker run --cpus="1.5" <image>

# Limit CPU shares
docker run --cpu-shares=512 <image>
```

## Quick Reference Examples

### Complete Workflow - Go Server
```bash
# Build Go binary
go build -o goserver main.go

# Build Docker image
docker build -t yasssin/goserver:latest .

# Run container
docker run -d --name myserver -p 8080:8080 -e PORT=8080 yasssin/goserver

# View logs
docker logs -f myserver

# Stop and remove
docker stop myserver && docker rm myserver
```

### Complete Workflow - Python App
```bash
# Build Docker image
docker build -f Dockerfile.py -t bookbot .

# Run container
docker run -d --name bookbot bookbot

# Execute command in container
docker exec -it bookbot python -c "print('Hello')"

# Copy file from container
docker cp bookbot:/output.txt ./

# Clean up
docker stop bookbot && docker rm bookbot
```

### Network Example
```bash
# Create network
docker network create mynetwork

# Run containers on network
docker run -d --name web --network mynetwork nginx
docker run -d --name api --network mynetwork node:18

# Containers can communicate using container names
docker exec web ping api

# Clean up
docker stop web api && docker rm web api
docker network rm mynetwork
```

### Git Bash on Windows - Path Conversion Issues
```bash
# Problem: Path conversion errors
docker exec -it container /bin/sh
# Error: C:/Program Files/Git/usr/bin/sh: not found

# Solution 1: Double slashes
docker exec -it container //bin/sh

# Solution 2: winpty
winpty docker exec -it container /bin/sh

# Solution 3: Disable path conversion
MSYS_NO_PATHCONV=1 docker exec -it container /bin/sh

# Solution 4: Use PowerShell or CMD instead
```

## Useful One-Liners

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Remove all unused resources
docker system prune -a --volumes

# Get container IP address
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container-id>

# Copy files between containers
docker cp container1:/file.txt - | docker cp - container2:/file.txt

# Export container filesystem
docker export <container-id> > backup.tar

# Import image from tar
docker import backup.tar myimage:latest

# Save image to tar
docker save -o myimage.tar myimage:latest

# Load image from tar
docker load -i myimage.tar
```

---

**Remember:**
- Container names must be unique
- Use `docker ps -a` to see stopped containers
- Use `-f` flag to force operations
- Use `-d` for detached (background) mode
- Use `-it` for interactive terminal mode
- Always clean up unused resources to save disk space
