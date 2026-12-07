\# Docker Web App



A simple web page served from a Docker container.



\## Run it locally 



docker build -t docker-web-app .

docker run -d -p 8080:80 docker-web-app



Then open http://localhost:8080



\## Roadmap

* \- \[x] Dockerize the app
* \- \[ ] CI with GitHub Actions
* \- \[ ] Deploy to AWS EC2
* 

