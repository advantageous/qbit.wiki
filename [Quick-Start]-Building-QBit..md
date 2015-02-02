##Overview
QBit is a queuing library for [microservices. ] (http://www.brunton-spall.co.uk/post/2014/05/21/what-is-a-microservice-and-why-does-it-matter/) It is similar to many other projects. QBit is just a library not a platform. QBit has libraries to put a service behind a queue. You can use QBit queues directly or you can create a service. A service is a Java class whose methods are executed via queues. QBit implements apartment model threading and is similar to the Actor. QBit does not use a disruptor. It uses regular Java Queues. QBit can do 100 million ping pong calls per second which is an amazing speed. QBit also supports calling services via REST, and WebSocket.

## Building QBit.

This Wiki will walk through the process of building the QBit framework on your machine.



##What you will build
You will build this very powerful and fast framework called QBit using gradle. 
##How to complete this guide
In order to complete this guide successfully you will need the following installed on your machine:

- Gradle; if you need help installing it, visit [Installing Gradle. ](http://www.gradle.org/docs/current/userguide/installation.html)
- Your favorite IDE or text editor (we recommend [Intellig IDEA ] (https://www.jetbrains.com/idea/) latest version).
- [JDK ] (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) 1.8 or later.

Now that your machine is all ready let's get started:
- [Download QBit ] (https://github.com/fadihub/qbit/archive/master.zip) and unzip the source repository for this guide, or clone it using Git with your terminal:
```bash
git clone https://github.com/fadihub/qbit.git
```

cd into `~/qbit` then run the following:
```bash
gradle clean build install
```
This will take a few minutes especially if you are using gradle for the first time.

Congrats now you have QBit installed on your machine, some of its microservices: 

-[TODO web microservice server ] (https://github.com/advantageous/qbit/wiki/%5BQuick-Start%5D-Building-a-TODO-web-service-server-with-QBit)
 
-[TODO web microservice client ] (https://github.com/advantageous/qbit/wiki/%5BQuick-Start%5D-Building-a-TODO-web-microservice-client-with-QBit)

-Rest server

-Rest client

?????



##Related articles
[High speed microservices ] (http://rick-hightower.blogspot.com/2015/01/high-speed-soa.html)




