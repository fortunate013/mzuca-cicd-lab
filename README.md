
# MZ-UCA CI/CD Lab

This project is a simple web page. Docker packages it so it can run in a container.

## Run the website

Build the image:

```sh
docker build -t mz-uca-cicd-lab .
```

Start the website:

```sh
docker run -d --name mz-uca-cicd-lab-container -p 8081:80 mz-uca-cicd-lab
```

Open [http://localhost:8081](http://localhost:8081) in your browser.

## Check for security issues

Scan the image with Trivy:

```sh
trivy image mz-uca-cicd-lab
```

Review any findings and fix serious issues before using the image in production.

## Upload to AWS

The image can be uploaded to AWS ECR in the Cape Town region (`af-south-1`). You need AWS CLI access and permission to upload images to ECR.
=======
# mzuca-cicd-lab
>>>>>>> 48ab8917a689eebd40c2834b1dd76314c7ebc091
