# DT1 2026 : Enabling Technologies, Assignment 1

The assignment description and requirements are on Moodle.

## Introduction
The small flask application presented here is a proxy that we use to interact with OpenRouter API.
Your job is to deploy and interact with OpenRouter API using this proxy. The interface will be built
using Streamlit. </br></br>
This assignment covers the first 3 learning cycles:
- Software Architecture
- API Design
- Cloud Computing

Different aspects of the assignment covers all the three cycles. Please go back to the lecture materials
in case there is something you don't understand. In addition, we provide materials here that we believe
will act as hints for successfully completing the assignment.

**NOTE: The code has been developed and tested on Ubuntu (Debian)/MacOS. You will be using Ubuntu on the Google 
Cloud Platform. For local testing, you might need to find the appropriate information and corresponding adjustments.**

## Codebase
- api.py: contains all the code for the api layer including the API routes
- frontend.py: the user interface that you that users can interact with
- Pipfile, Pipfile.lock: dependency file for running the codebase
- 2 Dockerfiles: docker build configuration for the api and frontend
- compose.yaml: docker compose file to start and stop docker images
- .env_example: the environment variables you will need in the .env file you should create locally (compose.yaml expects this)

## Supplementary Materials
### Software Architecture
- You can use TLDraw for diagramming: https://www.tldraw.com/ [you can use any other tool if you prefer, like LucidCharts, Miro etc.]
### Streamlit
Here is something to get you started: https://dev.to/niveshbansal07/streamlit-beginner-guide-with-examples-317d
### API Design
- Curl for testing your docker container locally: https://daniel.haxx.se/blog/2021/05/31/curl-localhost-as-a-local-host/
### Cloud Computing
- Installing Docker on Debian: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-10
- You can use ```sudo passwd``` to set the password once you login to your GCP VM.
- Dockerize your application: https://docs.docker.com/get-started/02_our_app/
- Run Dockerfile: https://www.datacamp.com/tutorial/run-a-docker-image
- Docker image to Docker Hub: https://docs.docker.com/get-started/04_sharing_app/
- Firewall Rules on GCP: https://www.howtogeek.com/devops/how-to-open-firewall-ports-on-a-gcp-compute-engine-instance/
- In case you would like to work using your local terminal: https://cloud.google.com/sdk/docs/install-sdk#linux
- Docker Compose: https://betterstack.com/community/guides/scaling-docker/docker-compose-getting-started/
- ## My Work – Assignment 1

### 1. What I did

In this assignment, I worked with Streamlit, Flask, Docker and Google Cloud to set up a simple AI chat application.

The idea is that a user writes a question in Streamlit, and the application sends it to OpenRouter through the Flask backend. The answer is then shown in the Streamlit interface.

I used the Python files provided for the assignment and focused mainly on setting up the system and making the different parts work together.

### 2. How the system works

My application has two main parts:

- **Frontend (Streamlit):** This is where the user enters a message and sees the answer.
- **Backend (Flask):** This receives the message from Streamlit and sends the request to OpenRouter.

OpenRouter connects to the AI model and returns the response.

The frontend and backend run in separate Docker containers. I used Docker Compose to start them together.

I also included an architecture diagram in the repository to show how the different components are connected.

### 3. Docker and Docker Hub

I built Docker images for the frontend and backend using the provided Dockerfiles.

At first, I had to make sure the images would work on my Google Cloud machine because I was building them on my Mac.

After building the images, I uploaded them to Docker Hub.

- Frontend: `riyabk00/dt1-frontend` (public)
- Backend: `riyabk00/riyabk` (private)

### 4. Google Cloud

I created an Ubuntu virtual machine on Google Cloud and connected to it using SSH.

Then I installed Docker and Docker Compose, downloaded my images from Docker Hub and started both containers using the `compose.yaml` file.

The Streamlit application runs on port 8501, and Flask uses port 5001.

### 5. API key and firewall

I created an OpenRouter account and used the API key provided by my professor to connect my application to the AI model.

I stored the key in a `.env` file instead of uploading it to GitHub.

I also created a firewall rule in Google Cloud to allow access to the Streamlit application from my own public IP address and the BFH IP range provided by my professor.

### 6. Problems I faced

I had a few problems while setting up the application.

One problem was with my `.env` file. I accidentally had some extra characters in it, so Docker Compose could not read the file. After checking it, I removed the incorrect characters and saved it again.

Another problem happened when I first tested the chat. The page opened correctly, but after sending "Hello", I received a 500 error.

I checked the Docker logs and found that OpenRouter was returning a 401 authentication error. I created another API key, updated the `.env` file and restarted the frontend.

After that, I tested the chat again and received a response successfully.

### 7. What could be improved

The application works, but there are some things that could be improved.

For example, the connection uses HTTP instead of HTTPS, and the API key is passed in a request URL. This is not a good approach for a real application because it could expose sensitive information.

The interface is also quite basic. I could improve it by making the chat easier to use and adding more options for users.

### 8. Account information

- GitHub: `riyabk-web`
- Docker Hub: `riyabk00`
