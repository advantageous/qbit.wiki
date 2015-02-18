QBit supports REST and WebSocket. 

As part of its REST support, it supports arguments to service methods which are URI params.
You can also use request params. 

Let's demonstrated this.

First a service class.

```java

    @RequestMapping("/adder-service")
    public class AdderService {


        @RequestMapping("/add/{0}/{1}")
        public int add(@PathVariable int a, @PathVariable int b) {

            return a + b;
        }
    }

```

QBit uses the same style annotations as Spring MVC. We figure these are the ones that most people are familiar with. Since QBit focuses just on Microservice, it just supports JSON. No XML. No SOAP. No way!



## WebSocket
You can always invoke QBit services via a WebSocket proxy. 
The advantage of a WebSocket proxy is it allows you execute 1M RPC+ a second (1 million remote calls every second).


#### Using a microservice remotely with WebSocket
```java
       /* Start QBit client for WebSocket calls. */
        final Client client = clientBuilder()
                   .setPort(7000).setRequestBatchSize(1).build();


       /* Create a proxy to the service. */
        final AdderServiceClientInterface adderService =
                client.createProxy(AdderServiceClientInterface.class, 
                "adder-service");

        client.start();



       /* Call the service */
        adderService.add(System.out::println, 1, 2);

```

The output is 3.

```output
3
```


The above uses a WebSocket proxy interface to call the service async. 

```java

    interface AdderServiceClientInterface {

        void add(Callback<Integer> callback, int a, int b);
    }
```

## REST call with URI params

The last example uses WebSocket. You could also just use REST.
REST is nice but it is going to be slower than WebSocket support. 

QBit ships with a nice little HTTP client.
We can use it.

You can use it to send async calls and websocket messages with the HTTP client.


Here we will use the http client to invoke our remote method:

#### Using a microservice remotely with WebSocket
```java


        HttpClient httpClient = httpClientBuilder()
                .setHost("localhost")
                .setPort(7000).build();

        httpClient.start();
        String results = httpClient
                   .get("/services/adder-service/add/2/2").body();
        System.out.println(results);

```


The output is 4.

```output
4
```

## Accessing our microservice from curl

You can also access the service from curl.

```bash
$ curl http://localhost:7000/services/adder-service/add/2/2
```

##Full example

```java

```