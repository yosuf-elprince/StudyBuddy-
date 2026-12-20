# StudyBuddy \- Task Management SPA App

## Overview

StudyBuddy is a Single Page Application (SPA) designed to help students organize their academic life efficiently. The application provides tools for task management, habit tracking, and learning resource organization through a simple and user\-friendly interface.

## Features

- Task creation and management
- Habit tracking system
- Learning resources organization
- Responsive user interface
- Single Page Application architecture
- Easy\-to\-use design for students

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Nginx
- Docker

## Project Structure


StudyBuddy-/
│
├── .github/
│   └── workflows/
│
├── docs/
│   ├── notes.md
│   └── screenshots/
│
├── .dockerignore
├── .gitignore
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
├── app.js
├── docker-compose.yml
├── health.html
├── index.html
├── resources.json
└── style.css


## Docker Setup

### Build the Docker Image

docker build \-t studybuddy .

### Run the Container

docker run \-d \-p 8080:80 \-\-name studybuddy\-app studybuddy

### Access the Application

Open the browser and visit:

[http://localhost:8080](http://localhost:8080)

### Stop the Container

docker stop studybuddy\-app

### Remove the Container

docker rm studybuddy\-app

## Docker Compose

To start the application using Docker Compose:

docker compose up \-d

To stop the application:

docker compose down

## Testing

After running the container:

1. Open the application in a web browser.
2. Verify that the homepage loads correctly.
3. Verify that all main interface elements are displayed properly.
4. Confirm that the application is accessible through port 8080.

Assignment Documentation
This project was containerized using Docker.

## Documentation

Additional notes are available in:

docs/notes.md

Screenshots are stored in:

docs/screenshots/

## Author

Yosuf Zoher Eldaor

## License

This project is licensed under the MIT License.


## Assignment 3: VPS deployment status

- **Remote rehearsal:** The team used the iximiuz Docker Playground, an expiring Linux VM, to rehearse the Git and Docker steps. The playground is separate from Render and is not the grading endpoint.
- **Public demo (Render):** [StudyBuddy](https://studybuddy-rw3q.onrender.com/) and [health check](https://studybuddy-rw3q.onrender.com/health.html). Render's Free web service is managed hosting, not the SSH-accessible VPS used for the terminal steps. It may sleep after inactivity, so the first visit can be slower.
- **VPS production URL for the assignment:** Not yet verified. Do not use the Render demo as evidence that the commands below ran on the public host. The instructor should confirm whether the separate rehearsal and demo are an acceptable alternative.

### Deploy on an approved Ubuntu VPS

Use a Linux VPS you are authorized to administer. Connect to its SSH or browser terminal. If the packages are missing on Ubuntu, install and start them:

```sh
sudo apt-get update
sudo apt-get install -y git docker.io curl
sudo systemctl enable --now docker
```

Verify Git and Docker Engine on that VPS, then clone and build:

```sh
git --version
sudo docker version
git clone https://github.com/yosuf-elprince/StudyBuddy-.git
cd StudyBuddy-
git rev-parse --short HEAD
sudo docker build -t studybuddy .
```

Run the image. If the host assigns a different public port, use that port consistently. Allow only the chosen web port in the provider firewall in addition to your authorized administrative access.

```sh
sudo docker run -d --restart unless-stopped --name studybuddy-app -p 8080:80 studybuddy
sudo docker ps --filter name=studybuddy-app
curl -fsS http://127.0.0.1:8080/health.html
```

Then open the assigned public URL from outside the VPS in a signed-out browser, and verify the dashboard and `/health.html`. The loopback health check is not proof of public access. Keep the Git/Docker, clone, build, running-container and external-browser captures for the same deployment. Add only the approved, privacy-checked captures to `docs/screenshots/`.
