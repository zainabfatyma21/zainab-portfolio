# Zainab Fatima - Portfolio

My personal portfolio website built for the Operating Systems Lab project. It runs locally using Docker and is deployed publicly with GitHub Pages.

## Tech Stack
- HTML
- CSS
- JavaScript
- Docker
- Nginx

## Run with Docker

Build the image:
docker build -t zainab-portfolio .

Run the container:
docker run -d -p 8080:80 --name my-portfolio zainab-portfolio

Open http://localhost:8080 in your browser.
