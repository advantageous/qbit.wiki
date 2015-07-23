Recently someone asked me if you could capture the request parameters from a request with QBit REST support. You can.

QBit has this interface.

#### BeforeMethodCall
```java
package io.advantageous.qbit.service;

import io.advantageous.qbit.message.MethodCall;

/**
 * Use this to register for before method calls for services.
 * <p>
 * created by Richard on 8/26/14.
 *
 * @author rhightower
 */
public interface BeforeMethodCall {

    boolean before(MethodCall call);
}

```

With this interface you can intercept a method call. If you register it with a `ServiceQueue` via the `ServiceBuilder` then the method interception happens in the same thread as the service queue method calls.

If you return false from the before method then the call will not be made. You can also intercept calls at the `ServiceBundle` and the `ServiceEndpointServer` levels using the `EndpointServerBuilder` and the `ServiceBundleBuilder`. When you register a `BeforeMethodCall` with a service bundle or and server end point, it gets called before the method is enqueued to the actual service queue. When you register a `BeforeMethodCall` with a service queue, it gets called right before the method gets invoked in the same thread as the service queue, i.e., in the service thread, which is most useful for capturing the `HttpRequest`.

But let's say that you want to access the `HttpRequest` object to do something special with it. Perhaps read the request params. 

This is possible. One merely has to intercept the call. Every `Request` object has a property called `originatingRequest`. A `MethodCall` is a `Request` object as is an `HttpRequest`. This means that you just have to intercept the call with `BeforeMethodCall` grab the `methodCall`, and then use it to get the `HttpRequest`.


#### Service example

```java

/**
 * Created by rhightower.
 */
@RequestMapping("/api")
public class PushService {

    private final ThreadLocal<HttpRequest> currentRequest;

    public PushService() {
        this.currentRequest = new ThreadLocal<>();
    }


    @RequestMapping(value = "/event", method = RequestMethod.POST)
    public void event(final Callback<Boolean> callback, final Event event) {

        final HttpRequest httpRequest = currentRequest.get();
        System.out.println(httpRequest.address());
        System.out.println(httpRequest.params().size());
        ...
    }

```

Now in the main method, we will need to construct the service and then register the service with the endpoint.

#### Register a ServiceQueue with an end point server
```java
final ManagedServiceBuilder managedServiceBuilder = ManagedServiceBuilder.managedServiceBuilder();

        final PushService pushService = new PushService();


        final ServiceEndpointServer serviceEndpointServer =  
                     managedServiceBuilder.getEndpointServerBuilder()
                                                            .setUri("/")
                                                            .build();

      ...


        final ServiceQueue pushServiceQueue = ...
        serviceEndpointServer.addServiceQueue("/api/pushservice", pushServiceQueue);
```

Notice when we create the service queue separately we have to register the address it is bound under.

When we create the service queue (`pushServiceQueue`) for `pushService`, we want to tell it to use the same response queue as our endpoint server and register the beforeCall lambda to capture the `HttpRequest` from the `MethodCall`.

#### Creating a lambda expression to populate the currentRequest from the originatingRequest of the MethodCall (call)
```java
        final ServiceQueue pushServiceQueue = managedServiceBuilder
                .createServiceBuilderForServiceObject(pushService) 
                .setResponseQueue(serviceEndpointServer.serviceBundle().responses())
                .setBeforeMethodCall(call -> {

                    pushService.currentRequest.set((HttpRequest) call.originatingRequest());
                    return true;
                })
                .buildAndStart();

```
