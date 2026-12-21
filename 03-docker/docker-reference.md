
# Docker Reference

## 1. What is Docker?

Docker is a platform used to package and run applications inside containers.

A container includes the application and its dependencies, helping it run consistently across environments.

**Key terms:**
- **Image:** Blueprint used to create containers.
- **Container:** Running instance of an image.
- **Dockerfile:** Instructions to build an image.
- **Registry:** Stores and distributes images (Docker Hub, JFrog, ACR).

## 2. How Docker Works

```mermaid
flowchart TD
    A[Application Code] --> B[Dockerfile]
    B --> C[Docker Image]
    C --> D[Container]
    D --> E[Running Application]
    C --> F[Container Registry]
```

## 3. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker version` | Check Docker version |
| `docker images` | List local images |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker pull nginx` | Download an image |
| `docker run nginx` | Create and start a container |
| `docker run -d nginx` | Run in background |
| `docker run -p 8080:80 nginx` | Map host port 8080 to container port 80 |
| `docker stop <container>` | Stop a container |
| `docker start <container>` | Start a stopped container |
| `docker rm <container>` | Remove a container |
| `docker rmi <image>` | Remove an image |
| `docker logs <container>` | View container logs |
| `docker exec -it <container> sh` | Open a shell inside a container |
| `docker inspect <container>` | Inspect container details |

## 4. Dockerfile

A Dockerfile contains instructions for building an image.

Example:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Important instructions:

- `FROM`: Base image.
- `WORKDIR`: Sets the working directory.
- `COPY`: Copies files into the image.
- `RUN`: Executes commands during image building.
- `ENV`: Sets environment variables.
- `EXPOSE`: Documents the port the application uses.
- `CMD`: Default command when the container starts.
- `ENTRYPOINT`: Defines the main executable.

## 5. Build and Run an Image

```bash
docker build -t my-app:v1 .
docker run -d -p 8080:80 --name my-container my-app:v1
```

Open `http://localhost:8080` to access the application.

## 6. Docker Networking

Containers use networks to communicate with each other.

Common network types:

- **Bridge:** Default network for standalone containers.
- **Host:** Container shares the host network.
- **None:** No network connectivity.
- **Custom bridge:** Allows containers to communicate using container names.

Useful commands:

```bash
docker network ls
docker network inspect bridge
docker network create my-network
docker network connect my-network my-container
```

## 7. Docker Volumes

Volumes persist data outside a container's writable layer.

```bash
docker volume create app-data
docker volume ls
docker volume inspect app-data
```

Run a container with a volume:

```bash
docker run -d \
  --name database \
  -v app-data:/var/lib/data \
  nginx
```

**Important:** Removing a container does not automatically remove its named volume.

## 8. Docker Compose

Docker Compose manages applications containing multiple containers.

Example `compose.yaml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  app:
    image: alpine
    command: ["sh", "-c", "echo App container started && sleep 3600"]
```

Commands:

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

## 9. Image Registries

A registry stores Docker images.

Examples:
- Docker Hub
- Azure Container Registry (ACR)
- JFrog Artifactory

Typical workflow:

```bash
docker build -t my-app:v1 .
docker tag my-app:v1 registry.example.com/my-app:v1
docker push registry.example.com/my-app:v1
docker pull registry.example.com/my-app:v1
```

## 10. Troubleshooting

| Problem | What to check |
|---|---|
| Container exits | `docker logs <container>` |
| Port unavailable | Check port mapping and host port usage |
| Image not found | Check image name and tag |
| Container cannot reach another | Check Docker network |
| Data disappears | Check volume mounting |
| Container uses too much memory | Check `docker stats` |

Useful commands:

```bash
docker logs <container>
docker inspect <container>
docker stats
docker events
```

## 11. Docker in DevOps

Docker helps DevOps engineers:
- Package applications consistently.
- Build and publish images through CI/CD.
- Run applications in isolated containers.
- Deploy containers to Kubernetes.
- Debug application and container issues.
