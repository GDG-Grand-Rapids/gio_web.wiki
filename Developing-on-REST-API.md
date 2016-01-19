# Overview
What follows is a basic introduction on how we recommend developing on the REST-API

# Starting the GIO-DB database
Using docker, obtain an instance of the gio-db database and run it by running the following command

```
docker run --name gio-db -p 5432:5432 -d gdggr/gio-db:0.0.3
```

This will start an empty postgres database.

# Build and Run the Rest Application locally
Instead of running the application in a Docker container, you want to run the application on your host / local machine.  Here are the instructions to build and run the application

```
mvn clean package && java -Dspring.profiles.active=local -DconfAdminPassword=nimda -jar target/*.jar
```

In one step, this will build the application by running the maven command to build it, and it will run the application with the **local** spring profile.
