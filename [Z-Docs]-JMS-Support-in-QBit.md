QBit has [JMS](https://en.wikipedia.org/wiki/Java_Message_Service) support. The JMS support will be similar for Kafka support and other persistent queues. You can use JMS queues, local queues and Kafka queues with the same interface. 

The JMS support works with ActiveMQ with little effort and can be easily be made to work with any JMS implementation via the `JmsServiceBuilder`. 


Two classes do the bulk of the integration with JMS as follows:

* `JmsService` does the low level communication with JMS.
* `JmsServiceBuilder` manages JNDI, creation of sessions, connections, destinations, etc.


Then there are three classes that adapt JMS `Queues` and `Topics` to QBit `Queues`.

* `JmsTextQueue` exposes a JMS queue or topic as QBit `Queue`
* `JmsTextReceiveQueue` exposes a JMS queue or topic as QBit `ReceiveQueue`
* `JmsTextSenderQueue` exposes a JMS queue or topic as QBit `SendQueue`


## Receive a messages from a queue

#### Receive a messages from a queue
```java

        /** Create a new JMS Builder which can emit JmsService objects. */
        final JmsServiceBuilder jmsBuilder = JmsServiceBuilder
                                            .newJmsServiceBuilder()
                                            .setHost("somehost").setPort(6355)
                                            .setDefaultDestination("foobarQueue");


        /** Create a QBit Queue that talks to JMS. */
        final Queue<String> textQueue = new JmsTextQueue(jmsBuilder);


        /** Create a QBit ReceiveQueue that talks to JMS. */
        final ReceiveQueue<String> receiveQueue = textQueue.receiveQueue();



        /** Get a message from JMS. */
        String message  = receiveQueue.pollWait();
        out.println(message);


        /** Keep getting messages. */
        while (message!=null) {
            message = receiveQueue.poll();
            out.println(message);
        }

        out.println("DONE");

```


## Send a messages to a queue
#### Send a messages to a queue
```java

        final JmsServiceBuilder jmsBuilder = JmsServiceBuilder.newJmsServiceBuilder()
                .setDefaultDestination("foobarQueue");
        final Queue<String> textQueue = new JmsTextQueue(jmsBuilder);
        final SendQueue<String> sendQueue = textQueue.sendQueue();

        sendQueue.send("foo");
        for (int i=0; i < 10; i++) {
            sendQueue.send("foo" + i);
        }
```

## Starting up a QBit listener to listen to a queue
#### Starting up a listener to listent to a queue

```java

        final ArrayBlockingQueue<Person> personsABQ = new ArrayBlockingQueue<>(100);

        personSendQueue.send(new Person("Geoff"));
        personSendQueue.send(new Person("Rick"));
        personSendQueue.flushSends();


        personQueue.startListener(personsABQ::add); //Listen to JMS and put everything in ArrayBlockingQueue

      //This is just an example not a suggestion on API usage. 

```