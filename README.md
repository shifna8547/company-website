
# Nexora Technologies - Company Website

## 1. Project Overview

Nexora Technologies is a modern, responsive company landing page developed using HTML5 and CSS3.

The website represents an IT solutions company that provides:

- Web Development
- Cloud Solutions
- DevOps Services

The project demonstrates frontend development and DevOps automation using Docker, Docker Hub, Jenkins and Nginx.

## 2. Technologies Used

### Frontend
- HTML5
- CSS3

### DevOps
- Git
- GitHub
- Docker
- Docker Hub
- Jenkins
- Nginx

### Deployment
- Linux Server
- Jenkins Build Agent
- Jenkins Deployment Agent

## 3. Project Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### File Description

**index.html**

Contains the complete website structure, including navigation, hero, about, services, why choose us, contact and footer sections.

**style.css**

Contains all website styling, layouts, hover effects and responsive media queries.

**Dockerfile**

Defines how to create the Docker image using the official Nginx image.

**Jenkinsfile**

Defines the automated CI/CD pipeline for building, pushing and deploying the Docker image.

**README.md**

Contains project documentation and deployment instructions.

## 4. Docker Implementation

Docker is used to package the website and its required files into a Docker image.

The official Nginx Alpine image is used as the base image.

### Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
COPY style.css /usr/share/nginx/html/style.css

EXPOSE 80
```

### Build Docker Image

```bash
docker build -t nexora-website .
```

### Run Docker Container

```bash
docker run -d -p 9090:80 --name nexora-website nexora-website
```

### Access Website

```text
http://SERVER-IP:9090
```

### Check Running Container

```bash
docker ps
```

### View Container Logs

```bash
docker logs nexora-website
```

### Stop Container

```bash
docker stop nexora-website
```

### Remove Container

```bash
docker rm nexora-website
```

## 5. Jenkins CI/CD Implementation

Jenkins is used to automate the application build and deployment process.

The project uses two separate Jenkins agents.

### Build Server

Agent label: `build-server`

Responsibilities:

1. Fetch source code from GitHub.
2. Build the Docker image.
3. Authenticate with Docker Hub using Jenkins credentials.
4. Push the Docker image to Docker Hub.

### Deployment Server

Agent label: `deploy-server`

Responsibilities:

1. Authenticate with Docker Hub.
2. Pull the newly built Docker image.
3. Stop the previous application container.
4. Remove the previous container.
5. Run the new application container.
6. Verify the website deployment.

## 6. CI/CD Pipeline Workflow

```text
             GitHub Repository
                     |
                     v
              Jenkins Pipeline
                     |
                     v
                BUILD SERVER
                     |
              Checkout Code
                     |
               Build Image
                     |
              Docker Login
                     |
              Push to Docker Hub
                     |
                     v
                 Docker Hub
                     |
                     v
              DEPLOYMENT SERVER
                     |
               Pull Image
                     |
           Stop Previous Container
                     |
           Remove Previous Container
                     |
              Run New Container
                     |
              Verify Deployment
                     |
                     v
              Live Website
```

## 7. Application Port Configuration

The application uses the following port mapping:

| Component | Port |
|---|---|
| Nginx inside container | 80 |
| Host server | 9090 |

Docker port mapping:

```bash
-p 9090:80
```

This means users can access the application through port 9090 on the deployment server, while Nginx listens on port 80 inside the container.

## 8. Jenkins Credentials

Docker Hub credentials are stored securely in Jenkins.

Credential configuration:

- Kind: Username with password
- ID: dockerhub-credentials
- Username: Docker Hub username
- Password: Docker Hub access token

Passwords and access tokens are not stored directly in the Jenkinsfile.

## 9. Deployment Verification

After deployment, Jenkins verifies the website using:

```bash
curl -fsS http://localhost:9090/
```

If the website responds successfully, the deployment verification stage passes.

The website can also be accessed through:

```text
http://DEPLOY-SERVER-IP:9090
```

## 10. Project Benefits

- Responsive company website.
- Lightweight Nginx-based Docker image.
- Automated Docker image creation.
- Secure Docker Hub authentication.
- Separate build and deployment servers.
- Automated application deployment.
- Container replacement during deployment.
- Deployment verification using HTTP requests.

## 11. Conclusion

This project demonstrates how a static company website can be containerized using Docker and automatically deployed using Jenkins.

It provides practical experience with GitHub integration, Docker image management, Jenkins Declarative Pipelines, Docker Hub and Nginx-based application hosting.
