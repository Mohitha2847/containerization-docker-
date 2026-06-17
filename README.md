# Dockerized Flask Application

This project demonstrates how to containerize a simple Python Flask application using Docker.

## Features

* Python Flask web application
* Docker containerization
* Minimal Docker image
* Browser accessible application

## Project Structure

Docker-Flask-App

* Dockerfile
* .dockerignore
* app/

  * main.py
  * requirements.txt
* assets/

  * running_app.png

## How to Run

1. Build the Docker image:

docker build -t flask-devops .

2. Run the Docker container:

docker run -p 5000:5000 flask-devops

3. Open the browser:

http://127.0.0.1:5000
http://172.17.0.2:5000

Expected Output:

Hello, DevOps!
