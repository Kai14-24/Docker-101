# Docker-101
This repository contains the solution for the Docker 101 tutorial lab.

Instructions to build the image
Run the following command in your terminal:
docker build -t 101-todo-app .

Instructions to run the container
To start the application on port 3000, use:
docker run -dp 3000:3000 101-todo-app

Then, open http://localhost:3000 in your browser.
