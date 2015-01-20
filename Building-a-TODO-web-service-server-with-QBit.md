## Building a TODO web service with QBit

This wiki will walk you through the process for building a Hello World TODO web service with QBit.


## Source code for example
You can find the source code for this example here:

https://github.com/advantageous/qbit/tree/master/qbit-examples/tutorial/todo-service

## What you will build
You will build a service that will accept HTTP GET/POST requests at:
```bash
curl http://localhost:8080/services/todo-service/todo/
```
Post a TODO item "Hello World" in this case using your terminal,

and respond with a JSON representation of a greeting or whatever you post:
```bash
{"description":"Hello","name":"World"}
```


## How to complete this guide
In order to complete this example successfully you will need the following installed on your machine:

- Gradle; if you need help installing it, visit [Installing Gradle. ](http://www.gradle.org/docs/current/userguide/installation.html)
- Your favorite IDE or text editor (we recommend Intellig IDEA latest version).
- JDK 1.8 or later.

Now that your machine is all ready let's get started:
Create a new Gradle project name it **todo-service**, under the project add a folder called __src__, under __src__ add a folder called __main__, under __main__ add a folder called __java__, under __java__ add a folder or a package called __io.advantageous.qbit.examples__, under this package create the following classes:
- __TodoItem__
- __TodoMain__
- __TodoService__

For the class __TodoItem__ copy and paste the following code:
```bash 
package io.advantageous.qbit.examples;

import java.util.Date;


public class TodoItem {


    private final String description;
    private final String name;
    private final Date due;

    public TodoItem(final String description, final String name, final Date due) {
        this.description = description;
        this.name = name;
        this.due = due;
    }

    public String getDescription() {
        return description;
    }

    public String getName() {
        return name;
    }

    public Date getDue() {
        return due;
    }
}
```

For the class __TodoMain__ copy and paste the following code:
```bash
package io.advantageous.qbit.examples;

import io.advantageous.qbit.server.ServiceServer;
import io.advantageous.qbit.server.ServiceServerBuilder;

public class TodoMain {

    public static void main(String... args) {
        ServiceServer server = new ServiceServerBuilder().build();
        server.initServices(new TodoService());
        server.start();
    }

}
```

For the class __TodoService__ copy and paste the following code:
```bash
package io.advantageous.qbit.examples;


import io.advantageous.qbit.annotation.RequestMapping;
import io.advantageous.qbit.annotation.RequestMethod;

import java.util.ArrayList;
import java.util.List;


@RequestMapping("/todo-service")
public class TodoService {


    private List<TodoItem> todoItemList = new ArrayList<>();


    @RequestMapping("/todo/count")
    public int size() {

        return todoItemList.size();
    }

    @RequestMapping("/todo/")
    public List<TodoItem> list() {

        return todoItemList;
    }

    @RequestMapping(value = "/todo", method = RequestMethod.POST)
    public void add(TodoItem item) {

        todoItemList.add(item);
    }

}
```

After doing all this, open up your terminal and change to this project's directory, then run this command:
```bash 
gradle idea
``` 
This will generate the necessary IDEA project files (IML, IPR, IWS). There is also a gradle plugin for Eclipse.

After you have done all this your project layout should look like the following:
```bash
.
├── build
│   ├── classes
│   │   └── main
│   │       └── io
│   │           └── advantageous
│   │               └── qbit
│   │                   └── examples
│   │                       ├── TodoItem.class
│   │                       ├── TodoMain.class
│   │                       └── TodoService.class
│   └── resources
│       └── main
├── build.gradle
├── settings.gradle
├── src
│   └── main
│       └── java
│           └── io
│               └── advantageous
│                   └── qbit
│                       └── examples
│                           ├── TodoItem.java
│                           ├── TodoMain.java
│                           └── TodoService.java
├── todo-service.iml
├── todo-service.ipr
└── todo-service.iws
```






If you like to skip all the above instructions, you can get the code from [here. ](https://github.com/advantageous/qbit/tree/master/qbit-examples/tutorial/todo-service)

## Test the service 
Now that your service is up, run JavaMain program, then using your favorite browser visit __http://localhost:8080/services/todo-service/todo/__ or open up your terminal and run the following command:
```bash
curl http://localhost:8080/services/todo-service/todo/
```
you should get the following:
```bash
[]
```
because you haven't posted anything yet.
Now we are ready to post "Hello World", in your terminal run the following command:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"name":"Hello","decription":"World"}' http://localhost:8080/services/todo-service/todo 
```
then visit __http://localhost:8080/services/todo-service/todo__ or curl it with your terminal you should get the following:
```bash
[{"description":"World","name":"Hello"}]
```
you can post as many todo items as you want.

To query the size of the todo list run the following command:
```bash
curl localhost:8080/services/todo-service/todo/count
``` 
  

##Summary 
You have just built and tested a TODO web service with QBit. See you in the next tutorial.