QBit supports REST. As part of its REST support, it supports arguments to service methods which are URI params.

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

## WebSocket
You can always invoke QBit services via a WebSocket proxy. 
The advantage of a WebSocket proxy is it allows you execute 1M RPC a second (1M remote calls).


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

## REST call with URI params

QBit ships with a nice little HTTP client.
You can use it to send async calls and websocket messages.
Here we will use it to invoke our remote method:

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

You can also access from curl.

```bash
$ curl http://localhost:7000/services/adder-service/add/2/2
```