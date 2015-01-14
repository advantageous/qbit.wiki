## Building a TODO web service with QBit

This wiki will walk you through the process for building a Hello World TODO web service with QBit.


## What you will build
You will build a service that will accept HTTP GET/POST requests at:
```bash
curl http://localhost:8080/services/todo-service/todo/
```
Post a TODO item "Hello World" in this case using your terminal.

and respond with a JSON representation of a greeting or whatever you post:
```bash
{"description":"Hello","name":"World"}
```


## How to complete this guide
In order to complete this example successfully you will need the following installed on your machine:

- Gradle; if you need help installing it, visit [Installing Gradle. ](http://www.gradle.org/docs/current/userguide/installation.html).
- Your favorite IDE or text editor (we recommend Intellig IDEA latest version).
- JDK 1.6 or later.


## Test the service 

##Summary 