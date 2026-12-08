# MZ-UCA CI/CD Lab

This project demonstrate a MZ-UCA application web page. Docker packages it so it can run in a container.

## Run the website

Build the image:
docker build -t mz-uca-cicd-lab .
Start the website
docker run -d --name mz-uca-cicd-lab-container -p 8081:80 mz-uca-cicd-lab
Open [http://localhost:8081](http://localhost:8081) in the browser.

## Check for security issues

Scan the image with Trivy:
trivy image mz-uca-cicd-lab

Review findings and fix serious issues before using the image in production.

## Upload to AWS
The image is uplpaded to AWS ECR
