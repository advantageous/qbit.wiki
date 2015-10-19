You have to invoke it via the service bundle of the ServiceEndpointServer.
The serviceBundle will have the callback handler. Currently only one callback handler can be active per service queue. The serviceBundle callback handling is smart enough to handle the REST invoke case and the regular case.


```java
package io.advantageous.qbit.spring.rest;


import io.advantageous.qbit.annotation.RequestMapping;

@RequestMapping("/hw")
public class HelloWorld {


    @RequestMapping("/hello/")
    public String hello() {
        System.out.println("HELLO!");
        return "hello";
    }
}

```

```java
        final ServiceEndpointServer serviceEndpointServer = EndpointServerBuilder
                .endpointServerBuilder()
                .setPort(port).build();

        final Queue<Response<Object>> responses = serviceEndpointServer.serviceBundle().responses();

        final ServiceBuilder serviceBuilder = ServiceBuilder
                .serviceBuilder().setResponseQueue(responses)
                .setServiceObject(new HelloWorld());

        final ServiceQueue serviceQueue = serviceBuilder.build();
        serviceEndpointServer.addServiceQueue("helloworld", serviceQueue);

        serviceQueue.startServiceQueue();


        serviceEndpointServer.startServer();
        Sys.sleep(1_000);

        final HttpClient httpClient = HttpClientBuilder.httpClientBuilder()
                .setPort(port).buildAndStart();


        final HttpTextResponse httpTextResponse = httpClient.get("/services/hw/hello/");

        assertEquals("\"hello\"", httpTextResponse.body());
        assertEquals(200, httpTextResponse.code());
        assertEquals("application/json", httpTextResponse.contentType());

```
