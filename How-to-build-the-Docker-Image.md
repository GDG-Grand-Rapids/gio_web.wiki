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

When developing, I use the following as the docker name **crhenry/gio-rest**.
