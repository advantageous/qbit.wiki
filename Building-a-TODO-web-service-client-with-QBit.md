## Building a TODO web service client with QBit

This picks up where the last left off.

## What you will build
 TODO

## Source code

You can find the source code here

https://github.com/advantageous/qbit/tree/master/qbit-examples/tutorial/todo-service-websocket-client

## How to complete this guide
In order to complete this example successfully you will need the following installed on your machine:

- Gradle; if you need help installing it, visit [Installing Gradle. ](http://www.gradle.org/docs/current/userguide/installation.html).
- Your favorite IDE or text editor (we recommend Intellig IDEA latest version).
- JDK 1.8 or later.

Now that your machine is all ready let's get started:
Create a new Gradle project name it **todo-service**, under the project add a folder called __src__, under __src__ add a folder called __main__, under __main__ add a folder called __java__, under __java__ add a folder or a package called __io.advantageous.qbit.examples__, under this package create the following classes:
- __TodoItem__
- __TodoClientMain__
- __TodoServiceClientInterface__

For the class __TodoItem__ copy and paste the following code:
```java 
package io.advantageous.qbit.examples.client;

import java.util.Date;


public class TodoItem {


    private String description;
    private String name;
    private Date due;

    public TodoItem(final String description, final String name, final Date due) {
        this.description = description;
        this.name = name;
        this.due = due;
    }

    public TodoItem(String description) {

        this.description = description;
        name = description;
        due = new Date();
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


    public void setDescription(String description) {
        this.description = description;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setDue(Date due) {
        this.due = due;
    }
}
```

For the class __TodoClientMain__ copy and paste the following code:
```java

package io.advantageous.qbit.examples.client;


import io.advantageous.qbit.client.Client;
import io.advantageous.qbit.client.ClientBuilder;
import org.boon.core.Sys;

/**
 * Created by fadi on 1/9/15.
 */
public class TodoClientMain {

    public static void main(String... args) {

        String host = "localhost";

        int port = 8080;


        Client client = new ClientBuilder().setPort(port).setHost(host).setPollTime(10)
                .setAutoFlush(true).setFlushInterval(50).setRequestBatchSize(50)
                .setProtocolBatchSize(50).build();

        TodoServiceClientInterface todoService =
                client.createProxy(TodoServiceClientInterface.class, "todoService");

        client.start();


        todoService.add(new TodoItem("Buy Milk"));
        todoService.add(new TodoItem("Buy Hot dogs"));

        client.flush();


        todoService.list(todoItems -> { //LAMBDA EXPRESSION Java 8

            for (TodoItem item : todoItems) {
                System.out.println("TODO ITEM " + item.getDescription() + " " + item.getName() + " " + item.getDue());
            }
        });

        client.flush();

        Sys.sleep(1000);



    }
}


```

For the class __TodoServiceClientInterface__ copy and paste the following code:
```java
package io.advantageous.qbit.examples.client;

import io.advantageous.qbit.service.Callback;

import java.util.List;

public interface TodoServiceClientInterface {

    void list(Callback<List<TodoItem>> handler);

    void add(TodoItem todoItem);


}
```

After doing all this, open up your terminal and change to this project's directory, then run this command:
```bash 
gradle idea
``` 
This will generate the necessary IDEA project files (IML, IPR, IWS). There is also a gradle plugin for Eclipse.

After you have done all this your project layout should look like the following:
?????






If you like to skip all the above instructions just Download and unzip the project here
?????   

TODO

## Test the client
TODOD  

##Summary 
You have just built and tested a TODO web service with QBit. See you in the next tutorial.