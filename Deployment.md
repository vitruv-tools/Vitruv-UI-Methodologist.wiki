## Backend Deployment

### 1. Build the JAR Locally
Compile and package the application on your local machine:
`bash
mvn clean package
`

### 2. Copy the JAR to the Server
Upload the generated JAR file to the server's home directory. 
`bash
scp -i <path/to/your/private_key> target/app.jar ubuntu@<server-ip>:~/app.jar
`

### 3. Log into the Server
Connect to the server via SSH:
`bash
ssh -i <path/to/your/private_key> ubuntu@<server-ip>
`

### 4. Switch to Root User
Elevate your privileges to perform system and Docker operations:
`bash
sudo su
`

### 5. Move the JAR to the Target Directory
Transfer the uploaded JAR file to the correct backend deployment directory:
`bash
mv /home/ubuntu/app.jar /opt/methodologist/backend/app.jar
`

### 6. Rebuild and Start the Container
Navigate to the Docker Compose directory, then rebuild and spin up the backend container in detached mode:
`bash
cd /opt/methodologist
docker compose up -d --build backend
`

### 7. View the Logs
Check the backend container logs to ensure it is starting up correctly.

To stream live logs:
`bash
docker compose logs -f backend
`
To view only the last 100 lines:
`bash
docker compose logs --tail=100 backend
`

### 8. Health Check
Verify the application is running by hitting the actuator health endpoint:
`bash
curl http://localhost:8090/actuator/health
`
**Expected Response:** `{"status":"UP"}`

---

## Frontend Deployment

### 1. Log into the Server
Connect to the server via SSH:
`bash
ssh -i <path/to/your/private_key> ubuntu@<server-ip>
`

### 2. Go to the Frontend Directory
Navigate to the frontend project folder:
`bash
cd /opt/methodologist/frontend
`

### 3. Pull the Latest Changes
Fetch and merge the latest updates from the repository. *(Note: The `develop` branch is already set up as the tracking branch, so a plain pull is sufficient).*
`bash
sudo git pull
`

### 4. Build the Image
Build the frontend Docker image using the staging environment configuration:
`bash
sudo docker compose build --build-arg BUILD_ENV=staging frontend
`

> **Troubleshooting: Build fails during `npm run build:staging`**
> This is usually caused by a full disk on the staging server.
> 
> **Fix:** Clear the Docker builder cache to free up space:
> `bash
> sudo docker builder prune -a
> `
> Or, if you need to free up more space across the entire Docker system:
> `bash
> sudo docker system prune -a -f
> `
> Once complete, rerun the build command.

### 5. Start the Container
Spin up the updated frontend container in detached mode:
`bash
sudo docker compose up -d frontend
`

### 6. Check the Logs
Verify the frontend is running properly by streaming the container logs:
`bash
sudo docker compose logs -f frontend
`