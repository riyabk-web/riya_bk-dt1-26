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
## My Work – Assignment 1

### 1. What I did

In this assignment, I worked with Streamlit, Flask, Docker and Google Cloud to set up a simple AI chat application.

The idea is that a user writes a question in Streamlit, and the application sends it to OpenRouter through the Flask backend. The answer is then shown in the Streamlit interface.

I used the Python files provided for the assignment and focused mainly on setting up the system and making the different parts work together.

### 2. How the system works

My application has two main parts:

Frontend (Streamlit): This is where the user enters a message and sees the answer.

Backend (Flask): This receives the message from Streamlit and sends the request to OpenRouter.

OpenRouter connects to the AI model and returns the response.

The frontend and backend run in separate Docker containers on my Google Cloud virtual machine. I used Docker Compose to start them together.

When a user clicks the chat button, Streamlit sends an HTTP GET request to the /chat endpoint of the Flask backend. The backend sends the request to OpenRouter, and the AI-generated answer is returned to Streamlit as a JSON response.

I included the architecture diagram below to show the different components and how the information moves between them.

Architecture Diagram

![Architecture Diagram](Architecture%20diagram.png)

### 3. Docker and Docker Hub

I built Docker images for the frontend and backend using the provided Dockerfiles.

At first, I had to make sure the images would work on my Google Cloud machine because I was building them on my Mac. I used the linux/amd64 platform when building the images.

After building them, I uploaded them to Docker Hub.

Frontend: riyabk00/dt1-frontend:latest (public)

Backend: riyabk00/riyabk:latest (private)

The frontend and backend are two separate services, but Docker Compose allows them to run together.

### 4. Google Cloud

I created an Ubuntu virtual machine called dt1-ubuntu on Google Cloud and connected to it using SSH.

Then I installed Docker and Docker Compose, downloaded my images from Docker Hub and used the compose.yaml file to start both containers.

The Streamlit application runs on port 8501, and Flask uses port 5001.

Inside Docker, Streamlit connects to the Flask backend using the address http://api:5001. The name api refers to the backend service defined in Docker Compose.

I used the following command to start the application:

sudo docker compose up -d

To check whether the services were running, I used:

sudo docker compose ps

Both services were running, and I was able to open the Streamlit interface using my Google Cloud VM's external IP address and port 8501.

### 5. API key and firewall

I created an OpenRouter account and first tested the application using my own API key. Later, I used the API key provided by my professor for the assignment.

The application uses a .env file with two configuration variables:

OPENROUTER_API_KEY – used to authenticate requests to OpenRouter.

BASE_URL – used by Streamlit to connect to the Flask backend.

For the deployed application, BASE_URL is set to http://api:5001.

I kept the real API key in the .env file on my Google Cloud virtual machine instead of uploading it to GitHub.

I also created a firewall rule to allow access to the Streamlit application from my own public IP address and the BFH IP range provided by my professor (147.87.0.0/16). The rule allows TCP port 8501.

### 6. Problems I faced

I had a few problems while setting up the application.

One problem was with my .env file. I accidentally had some extra characters in it, so Docker Compose could not read the file. After checking it, I removed the incorrect characters and saved it again.

Another problem happened when I first tested the chat. The page opened correctly, but after sending "Hello", I received a 500 error.

I checked the Docker logs and found that OpenRouter was returning a 401 authentication error. I created another API key, updated the .env file and restarted the frontend.

Later, I switched to the API key provided by my professor and tested the application again.

I also had to rebuild the frontend Docker image after changing the Streamlit input field. Then I uploaded the new image to Docker Hub and updated the frontend container on Google Cloud.

### 7. Testing the Application

After deploying the application, I tested whether the different parts were communicating correctly.

I opened the Streamlit interface in my browser and entered a few simple questions.

For example:

User question: What is the capital of Switzerland?

AI response: The capital of Switzerland is Bern.

The application displayed a success message and showed the AI-generated answer.

I also improved the frontend so the input field clears automatically after submitting a question. This allows the user to enter another question more easily.

The final test showed that the frontend, Flask backend and OpenRouter were working together.

### 8. What Could Be Improved

The application works, but there are some things that could be improved.

For example, the browser connection uses HTTP instead of HTTPS, and the API key is passed in a request URL. This is not a good approach for a real application because it could expose sensitive information.

The interface is also quite basic. Although I added automatic input clearing, more features could be included, such as selecting different AI models or displaying previous questions and answers.

### 9. Account information

Account Information
- GitHub username: riyabk-web
- Docker Hub username: riyabk00
