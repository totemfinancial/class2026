
General Instructions
For every assignment:
1. Create a separate project directory.
2. Include all required configuration files.
3. Record the Docker commands you used in a commands.txt file.
4. Include a README.md explaining:
    * What the application does
    * How to build it
    * How to run it
    * How to test it
5. Capture the output of important commands.
6. Do not copy an existing completed project from the internet.
7. Use meaningful container names, image names, network names, and volume names.

Assignment 1: Multi-Stage Docker Build
Objective
Create a simple application and use a multi-stage Dockerfile to separate the build environment from the runtime environment.
Application Requirement
Create a small application using one of the following:
* Java with Maven
* Node.js
* Go
* Python with a build or dependency stage
The application should display:
Welcome to the Docker Multi-Stage Build Assignment
It may display the message in a browser or in the terminal.
Tasks
1. Create the application source code.
2. Create a Dockerfile containing at least two stages:
    * Build stage
    * Runtime stage
3. Install build tools only in the build stage.
4. Copy only the required application artifact into the runtime stage.
5. Build the Docker image.
6. Run the container.
7. Verify that the application works.
8. Compare the final image with an image built using a single-stage Dockerfile.

Deliverables
Submit:
multistage-basic/
├── application source files
├── Dockerfile
├── Dockerfile.single-stage
├── README.md
├── commands.txt
└── comparison.txt
The comparison.txt file must include:
* Single-stage image size
* Multi-stage image size
* Number of layers
* Build time
* Explanation of why the multi-stage image is smaller or cleaner

Assignment 2 Multi-Stage Web Application
Objective
Containerize a small web application using a multi-stage build.
Scenario
A development team has created a web application. The source code requires build tools, but the production container should contain only the generated application files.
Application Requirement
Create one of the following:
* React application served by Nginx
* Angular application served by Nginx
* Node.js application compiled from TypeScript
* Java Spring Boot application built with Maven
* Go HTTP web server
The web page must display:
Application Version: 1.0
Environment: Production
Tasks
1. Create the application.
2. Use one stage to build or compile the application.
3. Use a lightweight runtime image in the final stage.
4. Add a .dockerignore file.
5. Expose the application port.
6. Run the container using port mapping.
7. Verify the application using a browser or curl.
8. Change the application version to 2.0.
9. Rebuild the image using a different image tag.
10. Run both versions on separate host ports.
Expected Example
You should be able to test both versions separately:
Version 1.0 → Host port 8081
Version 2.0 → Host port 8082
Deliverables
multistage-web/
├── source code
├── Dockerfile
├── .dockerignore
├── README.md
├── commands.txt
└── test-results.txt

Assignment 3: Create a Distroless Container Image
Objective
Build a production-style container using a distroless base image.
Scenario
A security team wants to reduce the number of tools and operating system packages available inside the production container.
Application Requirement
Use an application suitable for a distroless image, such as:
* Java JAR
* Go binary
* Node.js application
* Python application, where supported by an appropriate distroless image
The application must expose a health endpoint:
/health
Expected response:
{
  "status": "UP"
}
Tasks
1. Create the application.
2. Build it using a normal build image.
3. Use a distroless image as the final runtime stage.
4. Run the application as a non-root user.
5. Expose the application port.
6. Verify the /health endpoint.
7. Attempt to open a shell inside the container.
8. Record and explain the result.
9. Inspect the container configuration.
10. Compare the distroless image with a traditional runtime image.
Required Comparison
Build two final images:
application:regular
application:distroless
Compare:
* Image size
* Number of layers
* Available shell
* Available package manager
* Default user
* Security advantages
* Troubleshooting limitations

Deliverables
distroless-app/
├── source code
├── Dockerfile
├── Dockerfile.regular
├── README.md
├── commands.txt
└── image-comparison.md


Assignment 4 Docker Bind Mount
Objective
Use a bind mount to make files from the host system available inside a container.
Scenario
A developer wants to edit website files locally and immediately see the changes inside an Nginx container.
Tasks
1. Create a directory named:
website
1. Create an index.html file.
2. Start an Nginx container.
3. Bind-mount the local website directory to the Nginx web content directory.
4. Map the container port to a host port.
5. Open the website in a browser.
6. Modify index.html on the host.
7. Refresh the browser and verify that the change appears without rebuilding the image.
8. Stop and remove the container.
9. Confirm that the host files still exist.
Required Page Content
The initial page must display:
Docker Bind Mount - Version 1
After modification:
Docker Bind Mount - Version 2
Deliverables
bind-mount/
├── website/
│   └── index.html
├── README.md
├── commands.txt
└── observations.txt

Assignment 5 Docker Named Volume
Objective
Use a Docker named volume to preserve application data after a container is deleted.
Scenario
A database container must retain its data even when the container is replaced.
Application Options
Use one of the following:
* MySQL
* PostgreSQL
* MariaDB
* MongoDB
Tasks
1. Create a named Docker volume.
2. Run a database container using the volume.
3. Create:
    * One database
    * One table or collection
    * At least three records
4. Stop the container.
5. Remove the container.
6. Start a new database container using the same volume.
7. Verify that the original data still exists.
8. Inspect the volume.
9. Determine where Docker stores the volume metadata.
10. Document the difference between deleting a container and deleting a volume.
Deliverables
named-volume/
├── README.md
├── commands.txt
├── database-commands.txt
└── persistence-test.txt
Assignment 6 Docker Networking
Objective
Create a custom Docker network and allow containers to communicate using container names.
Scenario
A web application needs to communicate with a backend service. The backend should not be directly exposed to the host.
Architecture
User
  |
  v
Frontend container
  |
  v
Backend container
Requirements
Create:
* One custom bridge network
* One backend container
* One frontend or client container
The backend should return:
Hello from the backend service
Tasks
1. Create a custom bridge network.
2. Run the backend container on the network.
3. Run a client container on the same network.
4. Access the backend using its container name.
5. Verify that Docker DNS resolves the container name.
6. Run another container on the default bridge network.
7. Attempt to access the backend from that container.
8. Record the result.
9. Inspect the custom network.
10. Identify the IP address assigned to each container.
