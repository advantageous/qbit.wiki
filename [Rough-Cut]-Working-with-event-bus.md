

QBit has an event bus.


You get the system event bus from the QBit factory:

```java

EventManager eventManager = QBit.factory().systemEventManager();

        
```

You can register for events like this:

```java


        String rick = "rick"; //channelName

        eventManager.register(rick, new EventConsumer<Object>() {
            @Override
            public void listen(Event<Object> event) {
                //puts(event);
                consumerMessageCount++;
            }
        });

```

The above registers for the event as a consumer.
You can only have one consumer.
The consumer gets called after all the subscribers.

To register as a subscriber, you would do this:

```java

        eventManager.register(rick, new EventSubscriber<Object>() {
            @Override
            public void listen(Event<Object> event) {
                System.out.println(event.getBody());
            }
        });
```

The body of the event holds the object you sent. 
You can send arrays or lists as the body and if you have a listener that uses an annotation, it will use the list or array to invoke the listener method. 

To use a CallBack instead of a EventListener, you would do this:

```java
        eventManager.register(rick, callbackEventListener(event -> {
            if (subscribeMessageCount < 1000) puts(event);
            subscribeMessageCount++;
        }));
```

You can also register class instance as listeners. To do this you use the @Listen annotation.

Here is an example listener using the @Listen annotation.

```java

    public static class MyEventListener {

        volatile int callCount = 0;

        @Listen("rick")
        void listen(String message) {
            callCount++;
        }
    }
```

To register the above you would use this:

```java


        MyEventListener myEventListener = new MyEventListener();

        eventManager.listen(myEventListener);
```


You send messages like this:

```java
        eventManager.send(rick, "Hello Rick");
```

If you are using the eventManager outside of a service in a QBit queue, then you have flush the eventManager after you are done using it.

```java
ServiceProxyUtils.flushServiceProxy(eventManager);
```

##Event Manager and QBit Services

You can use the EventManager with QBit Services.

Here are two example services.

```java

    public static class MyService {

        public void sendHi(String hi) {
            serviceContext().send("rick", "hello rick " + hi);
        }
    }

    public static class MyServiceConsumer {

        int callCount = 0;


        @Listen("rick")
        private void listen(String message) {

            puts(message);
            callCount++;
        }


        private int callCount() {
            return callCount;
        }


    }

```

The one service, sends a message to the other service using the event bus.

If you wanted the listener service to be a consumer instead of a subscriber, then you would do this:
```java


    public static class MyServiceConsumer {
        @Listen(value = "rick", consume = true)
        private void listen(String message) {

            puts(message);
            callCount++;
        }
    }

```

To use the services within QBit you could do this:

```java

    public static interface MyServiceClient  {

        void sendHi(String hi);
    }
...
        final MyServiceConsumer myServiceConsumer = new MyServiceConsumer();

        final MyService myService = new MyService();


        final Service consumerService = serviceBuilder()
                .setServiceObject(myServiceConsumer)
                .setInvokeDynamic(false).build();

        final Service senderService = serviceBuilder()
                .setServiceObject(myService)
                .setInvokeDynamic(false).build();



        final MyServiceClient clientProxy = 
              senderService.createProxy(MyServiceClient.class);

        clientProxy.sendHi("Hello");
        flushServiceProxy(clientProxy);



```

The advantage of using the event bus with QBit services is that the events come into the same
queue that handles the method calls so the events method calls are thread safe.
Everything comes in on the same thread. 

