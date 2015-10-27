You can proxy to another backend service. 

For example, let's say that we have the following backend service. 

#### HttpServer that acts as our backend endpoint
```java

package io.advantageous.qbit.example.proxy;

import io.advantageous.qbit.http.server.HttpServer;
import io.advantageous.qbit.http.server.HttpServerBuilder;


public class HttpServerMain {

    public static void main(String... args) throws Exception {
        final HttpServerBuilder httpServerBuilder = HttpServerBuilder.httpServerBuilder().setPort(8080);

        final HttpServer httpServer = httpServerBuilder.build();

        httpServer.setHttpRequestConsumer(request -> {
            request.getReceiver().response(200, request.getContentType(), request.body());
        });

        httpServer.startServer();
    }
}

```

This basically will echo back whatever is sent. Simple and easy. 
It is our example service in this case.

Notice that it is registered to port 8080.

To create an HttpProxy, we just listen on port 9090 and then forward requests to port 8080 where our service is.


#### HttpProxy example
```java
package io.advantageous.qbit.example.proxy;

import io.advantageous.qbit.http.server.HttpServerBuilder;
import io.advantageous.qbit.proxy.HttpProxy;
import io.advantageous.qbit.proxy.HttpProxyBuilder;
import io.advantageous.qbit.proxy.ProxyBuilder;

public class HttpProxyServerMain {

    public static void main(String... args) throws Exception {
        final HttpProxyBuilder httpProxyBuilder = HttpProxyBuilder.httpProxyBuilder();
        final HttpServerBuilder httpServerBuilder = httpProxyBuilder.getHttpServerBuilder();
        httpServerBuilder.setPort(9090);
        final ProxyBuilder proxyBuilder = httpProxyBuilder.getProxyBuilder();
        proxyBuilder.getHttpClientBuilder().setPort(8080);

        final HttpProxy httpProxy = httpProxyBuilder.build();

        httpProxy.start();
    }

}

```

Most of the magic happens in the `ProxyBuilder` and the `ProxyService/ProxyServiceImpl`. The `HttpProxy` is mainly just for example.

Now we just have to create a client (or use CURL) to drive this. We want to hit port 9090, which will then forward to port 8080 which is our echo service. 

#### HttpClient pointing to our proxy
```java
package io.advantageous.qbit.example.proxy;

import io.advantageous.qbit.http.client.HttpClient;
import io.advantageous.qbit.http.client.HttpClientBuilder;
import io.advantageous.qbit.http.request.HttpTextResponse;

import static io.advantageous.boon.core.IO.puts;

public class HttpClientMain {


    public static void main(String... args) throws Exception{

        final HttpClientBuilder httpClientBuilder = HttpClientBuilder.httpClientBuilder().setPort(9090);
        final HttpClient httpClient = httpClientBuilder.buildAndStart();

        for (int index =0; index < 100; index++) {
            final HttpTextResponse httpTextResponse = httpClient.postJson("/foo", "\"bar\"");
            puts(httpTextResponse);
        }
    }
}

```

####Output

```

HttpTextResponse(code:200contentType:application/json; charset="UTF-8"
body:
"bar"
)

```

