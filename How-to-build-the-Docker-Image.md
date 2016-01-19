# Overview
What follows are the necessary instructions on how to build the Docker Image.  These are the instructions that you must follow in order to successfully build the image so it an be used by others

## Step 1: Compile the codebase
Using the maven commands, compile the code base:

```
mvn clean install
```

## Step 2: Build the docker image
Use the following command to build the docker image

```
docker build -t <image_name> .
```

When developing, I use the following as the docker <image_name> **crhenry/gio-rest**.

## Step 3: Push the image to docker hub.

```
docker push <image_name>:<version>
```

As I stated before, the image name that I typically use is **crhenry/gio-rest** and the version name is whatever version that I want to push to docker hub
