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

## Strongly typed queue with JsonQueue.


If you want to not work with String and instead work with strongly typed object, you can combine the JMS support with the `JsonQueue`.



## Complete example
```java


import java.util.concurrent.atomic.AtomicReference

import io.advantageous.qbit.admin.{MicroserviceConfig, ManagedServiceBuilder}
import io.advantageous.qbit.system.QBitSystemManager
import scala.util.Properties._
import org.slf4j.LoggerFactory._


object Main extends App{

  var qBitSystemManagerAtomicReference: AtomicReference[QBitSystemManager] = null
  System.getProperty(MicroserviceConfig.CONTEXT + "file", "/app/conf/service.json")



  start(true)


  def start(wait:Boolean) {


    qBitSystemManagerAtomicReference = new AtomicReference[QBitSystemManager]()
    /**
     * Logger to log messages.
     */
    val managedServiceBuilder: ManagedServiceBuilder = ManagedServiceBuilder.managedServiceBuilder("queue-test-client")

    val logger = getLogger("com.apple.maps.calypso.queue.Main")

    val brokerURL = envOrElse("BROKER_URL", "http://localhost:8080")

    logger.info("STARTING...")

    val testClient = new TestQueueClientService(
        managedServiceBuilder.getStatServiceBuilder.buildStatsCollector,
        brokerURL)


    managedServiceBuilder.addEndpointService(testClient)


    logger.info("PORT_WEB {}", envOrElse("PORT_WEB", "9090").toInt)
    logger.info("BROKER_URL {}", brokerURL)

    managedServiceBuilder.setPort(envOrElse("PORT_WEB", "9090").toInt)

    managedServiceBuilder.getEndpointServerBuilder
      .setUri("/api/v1")
      .build
      .startServer


    configureAdmin(managedServiceBuilder)
    logger.info("Queue Broker is open for eBusiness")
    qBitSystemManagerAtomicReference.set(managedServiceBuilder.getSystemManager)
    if (wait) {
      managedServiceBuilder.getSystemManager.waitForShutdown()
    }

  }

  /**
   * Configure the admin (we will be able to get rid of this for the last release.
   * @param managedServiceBuilder managedServiceBuilder
   */
  private def configureAdmin(managedServiceBuilder: ManagedServiceBuilder) {
    val portAdmin = envOrElse("PORT_ADMIN", "6666").toInt
    managedServiceBuilder.getAdminBuilder.setPort(portAdmin)
    managedServiceBuilder.getAdminBuilder.setMicroServiceName("calypso.queue.test")
    managedServiceBuilder.getAdminBuilder.build.startServer
  }



  def shutdown() {
    qBitSystemManagerAtomicReference.get().shutDown()
  }

}

....

import java.lang

import java.util
import java.util.Collections

import io.advantageous.qbit.annotation.RequestMethod._
import io.advantageous.boon.core.Str
import io.advantageous.qbit.annotation.{QueueCallbackType, QueueCallback, RequestMapping}
import io.advantageous.qbit.http.HTTP
import io.advantageous.qbit.jms.{JmsTextQueue, JmsServiceBuilder}
import io.advantageous.qbit.queue.{JsonQueue, SendQueue, Queue}
import io.advantageous.qbit.reactive.{ReactorBuilder, Reactor}
import io.advantageous.qbit.service.stats.StatsCollector
import io.advantageous.qbit.util.Timer
import org.slf4j.{LoggerFactory, Logger}


@RequestMapping(Array("/queue-test-client"))
class TestQueueClientService(private val statsCollector: StatsCollector,
                             private val brokerURL : String,
                             private val reactor: Reactor = ReactorBuilder.reactorBuilder().build(),
                             private val timer: Timer = Timer.timer()) {

  private var time: Long = 0L
  private var listenerURL = ""
  private val logger: Logger = LoggerFactory.getLogger(classOf[TestQueueClientService])
  private var jmsQueue : Option[Queue[Record]] = None
  private var jmsSendQueue : Option[SendQueue[Record]] = None

  init()

  def init(): Unit = {
    listenerURL = HTTP.get(brokerURL + "/api/v1/broker/ip/address-port")
    val listenerURLParts = Str.split(listenerURL.replace("\"", ""), ':')


    val jmsServiceBuilder = JmsServiceBuilder.newJmsServiceBuilder()

    jmsServiceBuilder.setHost("1.queue.web.calypso-queue.maps-calypso.pv4.services.orchard.apple.com")

    if (listenerURLParts.length == 2) {
      jmsServiceBuilder.setPort(listenerURLParts(1).toInt)
    }

    jmsQueue = Option(new JsonQueue[Record](classOf[Record], new JmsTextQueue(jmsServiceBuilder)))
    jmsSendQueue = Option(jmsQueue.get.sendQueue())


    logger.info(s"LISTENER URL $listenerURL")
  }



  /** Read description in annotation. */
  @RequestMapping(value = Array("/send"), summary = "send", description = "send some records",
    returnDescription = " just send some records", method = Array(PUT))
  def sendRecords: lang.Boolean = {

    if (jmsSendQueue.isDefined) {
      for (i <- 1 to 100) {
        jmsSendQueue.get.send(new Record("hi mom" + i))
      }
    } else {
      init()
    }
    true
  }


  /** Read description in annotation. */
  @RequestMapping(value = Array("/receive"), summary = "receive records", description = "receive some records",
    returnDescription = " just receive some records", method = Array(PUT))
  def receiveRecords: util.List[Record] = {

    if (jmsQueue.isDefined) {
      val receiveQueue = jmsQueue.get.receiveQueue()

      var record: Record = receiveQueue.poll()

      val list = new util.ArrayList[Record]()

      if (record !=null)
        do {
          list.add(record)
          record = receiveQueue.poll()
        } while (record != null)
      list
    } else {
      init()
      Collections.emptyList()
    }
  }

  /** Time service. */
  @RequestMapping(value = Array("/time"), summary = "time", description = "Used to time service to see if it is up",
    returnDescription = "just returns current time")
  def getTime = time

  /** Build number increment this on every unique build to make sure the latest is in Orchard. */
  @RequestMapping(value = Array("/build"), summary = "build number",
    description = "Used to make sure we have the right version deployed", returnDescription = "returns the build number")
  def buildNumber = {
    "1-(10-12-2015)"
  }

  /** Process Reactor stuff. */
  @QueueCallback(Array(QueueCallbackType.LIMIT, QueueCallbackType.EMPTY))
  def process () {
    reactor.process()
    time = timer.time
  }


  /** Ping service. */
  @RequestMapping(value = Array("/ping"), summary = "ping", description = "Used to ping service to see if it is up",
    returnDescription = "just returns true")
  def ping : lang.Boolean = {
    true
  }

}

```