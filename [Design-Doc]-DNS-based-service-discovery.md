Both [SkyDNS/etcd](https://github.com/skynetservices/skydns) and [Consul](https://consul.io/) provide DNS support. QBit has support for [discovery via pushed json files](https://github.com/advantageous/qbit/blob/master/qbit/core/src/main/java/io/advantageous/qbit/service/discovery/spi/ServiceDiscoveryFileSystemProvider.java) (Chef, consul templating, etc), and from interacting directly with [Consul](https://github.com/advantageous/qbit/blob/master/qbit/consul-client/src/main/java/io/advantageous/consul/discovery/spi/ConsulServiceDiscoveryProvider.java).

To implement a `ServiceDiscovery` provider, one has to implement this interface:

#### ServiceDiscovery
```java
package io.advantageous.qbit.service.discovery.spi;

import io.advantageous.qbit.service.discovery.EndpointDefinition;
import io.advantageous.qbit.service.discovery.impl.ServiceHealthCheckIn;
import io.advantageous.qbit.util.ConcurrentHashSet;

import java.util.Collections;
import java.util.List;
import java.util.Queue;

/**
 * Service Discovery Provider.
 * created by rhightower on 3/24/15.
 */
public interface ServiceDiscoveryProvider {

    default void registerServices(Queue<EndpointDefinition> registerQueue) {
    }

    default void checkIn(Queue<ServiceHealthCheckIn> checkInsQueue) {
    }

    default List<EndpointDefinition> loadServices(String serviceName) {
        return Collections.emptyList();
    }

    default void unregisterServices(ConcurrentHashSet<EndpointDefinition> endpointDefinitions) {
    }
}
```

In the case of the file system based approach `checkIn`, `registerServices`, and `unregisterServices` are not used as the services are read from JSON files. In the case of the Consul implementation, `checkIn`, `registerServices` and `unregisterServices` delegate to calling Consul where `checkIn` is the service checking in with Consul before its Consul TTL runs out.


The SkyDNS model could at first just be a DNS model that is similar to the `ServiceDiscoveryFileSystemProvider` push JSON file approach, in that it only needs to provide `loadServices`. Later integration can be done with `etcd` to listen to changes, and then trigger a re-`loadServices`.


The `ServiceDiscoveryProvider` interface is used by the `ServiceDiscovery` impl which there is only one a this point `ServiceDiscoveryImpl`. The `ServiceDiscoveryImpl` takes a primary and a secondary `ServiceDiscoveryProvider` so if there is outage then one can use this secondary. This is the primary mechnsim it supports to fall back to JSON files using the `ServiceDiscoveryFileSystemProvider` if for example Consul is down. In this way a Consul outage, does not cause a complete outage. (Consul is reliable but new infrastructure that is using Consul is prone to non optimal Consul setups. This is more learning curve in my experience than any inherent problems with Consul.)

I propose initially to implement a `ServiceDiscoveryDNSProvider` which will expect DNS entries in the SkyDNS format so to speak.

