# Microservices Project using Docker, Docker Hub, and AWS ECR

# Architecture

![Architecture](Architecture.png)


```
                    Project 2.2 Architecture
      Containerizing Microservices and Publishing Images

                          Developer
                              │
                     Writes Frontend &
                      Backend Services
                              │
                              ▼
                     Git Project Directory
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
      Frontend Microservice           Backend Microservice
         (app.js)                       (server.js)
              │                               │
              └───────────────┬───────────────┘
                              ▼
                     Docker Build Process
                              │
               Creates Docker Images
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
      Frontend Docker Image          Backend Docker Image
              │                               │
              └───────────────┬───────────────┘
                              ▼
                      Tag Docker Images
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
          Docker Hub                    AWS ECR
       (Public Registry)           (Private Registry)
```

# Workflow

```
                  Project 2.2 Workflow

Create Frontend Service
          │
          ▼
Create Backend Service
          │
          ▼
Create Dockerfiles
          │
          ▼
Build Docker Images
          │
          ▼
Verify Images Locally
          │
          ▼
Tag Docker Images
          │
          ▼
Push Images to Docker Hub
          │
          ▼
Login to AWS ECR
          │
          ▼
Tag Images for ECR
          │
          ▼
Push Images to AWS ECR
          │
          ▼
Verify Images in Docker Hub
          │
          ▼
Verify Images in AWS ECR
```





## Beginner Friendly Complete Notes (AWS Ubuntu EC2)

---

# STEP 1 — Launch EC2 Ubuntu Instance

* AMI: Ubuntu 22.04
* Instance Type: t2.micro

## Security Group Ports

| Type       | Port  |
| ---------- | ----- |
| SSH        | 22    |
| Custom TCP | 3000  |
| Custom TCP | 5000  |
| Custom TCP | 27017 |

---

# STEP 2 — Connect to EC2

```bash
ssh -i your-key.pem ubuntu@YOUR-PUBLIC-IP
```

Example:

```bash
ssh -i ravi.pem ubuntu@13.232.10.20
```

---

# STEP 3 — Update Ubuntu

```bash
sudo apt update -y
sudo apt upgrade -y
```

---

# STEP 4 — Install Docker

```bash
sudo apt install docker.io -y
```

Start Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Verify:

```bash
docker --version
```

---

# STEP 5 — Give Docker Permissions

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

Verify:

```bash
docker ps
```

---

# STEP 6 — Install Node.js and npm

```bash
sudo apt install nodejs npm -y
```

Verify:

```bash
node -v
npm -v
```

---

# STEP 7 — Install AWS CLI

```bash
sudo apt install awscli -y
```

Verify:

```bash
aws --version
```

---

# STEP 8 — Create Project Folder

```bash
mkdir microservices-project
cd microservices-project
```

---

# STEP 9 — Create Project Structure

```bash
mkdir frontend backend database
```

Install tree command:

```bash
sudo apt install tree -y
```

Check structure:

```bash
tree
```

---

# TASK 1 — FRONTEND MICROSERVICE

## Move to frontend folder

```bash
cd frontend
```

## Initialize Node Project

```bash
npm init -y
```

## Install Express

```bash
npm install express
```

---

# Create Frontend Application

Create file:

```bash
nano app.js
```

Paste:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Frontend Service Running');
});

app.listen(3000, () => {
    console.log('Frontend running on port 3000');
});
```

Save:

* CTRL + O
* ENTER
* CTRL + X

---

# Run Frontend Application

```bash
node app.js
```

Browser:

```text
http://EC2-PUBLIC-IP:3000
```

Output:

```text
Frontend Service Running
```

Stop:

```bash
CTRL + C
```

---

# TASK 2 — BACKEND MICROSERVICE

Move:

```bash
cd ..
cd backend
```

Initialize:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

---

# Create Backend Application

Create file:

```bash
nano server.js
```

Paste:

```javascript
const express = require('express');
const app = express();

app.get('/api', (req, res) => {
    res.json({
        message: "Backend Service Running"
    });
});

app.listen(5000, () => {
    console.log('Backend running on port 5000');
});
```

Save and exit.

---

# Run Backend Application

```bash
node server.js
```

Browser:

```text
http://EC2-PUBLIC-IP:5000/api
```

Output:

```json
{
  "message": "Backend Service Running"
}
```

Stop:

```bash
CTRL + C
```

---

# TASK 3 — CREATE DOCKERFILES

## Frontend Dockerfile

Move frontend:

```bash
cd ../frontend
```

Create Dockerfile:

```bash
nano Dockerfile
```

Paste:

```dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

---

# Backend Dockerfile

Move backend:

```bash
cd ../backend
```

Create Dockerfile:

```bash
nano Dockerfile
```

Paste:

```dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

---

# TASK 4 — BUILD DOCKER IMAGES

## Build Frontend Image

```bash
cd ../frontend
docker build -t frontend-service:v1 .
```

Verify:

```bash
docker images
```

---

## Build Backend Image

```bash
cd ../backend
docker build -t backend-service:v1 .
```

Verify:

```bash
docker images
```

---

## Pull MongoDB Image

```bash
docker pull mongo
```

---

# TASK 5 — RUN CONTAINERS

## Run Frontend Container

```bash
docker run -d -p 3000:3000 --name frontend-container frontend-service:v1
```

---

## Run Backend Container

```bash
docker run -d -p 5000:5000 --name backend-container backend-service:v1
```

---

## Run MongoDB Container

```bash
docker run -d -p 27017:27017 --name mongodb mongo
```

---

## Verify Containers

```bash
docker ps
```

---

# TASK 6 — PUSH TO DOCKER HUB

## Login Docker Hub

```bash
docker login
```

---

## Tag Images

```bash
docker tag frontend-service:v1 YOURNAME/frontend-service:v1

docker tag backend-service:v1 YOURNAME/backend-service:v1

docker tag mongo YOURNAME/mongodb-service:v1
```

---

## Push Images

```bash
docker push YOURNAME/frontend-service:v1

docker push YOURNAME/backend-service:v1

docker push YOURNAME/mongodb-service:v1
```

---

# TASK 7 — PUSH TO AWS ECR

## Configure AWS

```bash
aws configure
```

---

## Login to AWS ECR

```bash
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com
```

---

## Tag Images for ECR

```bash
docker tag frontend-service:v1 ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com/frontend-service:v1

docker tag backend-service:v1 ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com/backend-service:v1

docker tag mongo ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com/mongodb-service:v1
```

---

## Push Images to ECR

```bash
docker push ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com/frontend-service:v1

docker push ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com/backend-service:v1

docker push ACCOUNT-ID.dkr.ecr.ap-south-1.amazonaws.com/mongodb-service:v1
```

---

# Useful Docker Commands

## View Images

```bash
docker images
```

## View Containers

```bash
docker ps
```

## Stop Container

```bash
docker stop container-name
```

## Remove Container

```bash
docker rm container-name
```

## Remove Image

```bash
docker rmi image-name
```

---

# Final Project Structure

```text
microservices-project
│
├── frontend
│   ├── Dockerfile
│   ├── app.js
│   ├── package.json
│
├── backend
│   ├── Dockerfile
│   ├── server.js
│   ├── package.json
│
└── database
```

---

# Viva Questions

## What is Docker?

Docker is a platform used to containerize applications.

## What is Docker Hub?

Docker Hub is a public container registry.

## What is AWS ECR?

AWS Elastic Container Registry is a private AWS container registry.
