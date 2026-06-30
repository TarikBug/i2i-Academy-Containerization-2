# i2i Academy Containerization-2

## Objective

This project demonstrates basic containerization by running a static HTML page inside an Nginx Docker container.

## Technologies Used

- Docker
- Docker Compose
- Nginx
- Google Cloud Platform
- Ubuntu VM

## Project Structure

i2i-Academy-Containerization-2/
- index.html
- docker-compose.yml
- README.md


## Containerization

Containerization is a lightweight virtualization method that packages an application with its dependencies so it can run consistently in different environments.  
It is useful because it reduces environment-related problems and makes deployment easier.  
Popular containerization technologies include Docker, Podman, containerd, CRI-O, and Kubernetes.  
Docker is simple and useful for small projects, while Kubernetes is more suitable for large-scale container orchestration.  
Containerization is commonly used in cloud deployment, CI/CD pipelines, microservices, and testing environments.


The project was deployed locally using Docker Compose.

Command used:

docker compose up -d

The application was accessed from:

http://localhost:8080


 Cloud Deployment

The same project was deployed on a Google Cloud VM.

Commands used on the VM:

sudo docker compose up -d
sudo docker ps
curl http://localhost:8080

The application was accessed using the VM external IP and port 8080.

## Output

Hello from i2i Academy Docker Container!