Both [SkyDNS/etcd](https://github.com/skynetservices/skydns) and [Consul](https://consul.io/) provide DNS support. QBit has support for [discovery via pushed json files](https://github.com/advantageous/qbit/blob/master/qbit/core/src/main/java/io/advantageous/qbit/service/discovery/spi/ServiceDiscoveryFileSystemProvider.java) (Chef, consul templating, etc), and from interacting directly with [Consul](https://github.com/advantageous/qbit/blob/master/qbit/consul-client/src/main/java/io/advantageous/consul/discovery/spi/ConsulServiceDiscoveryProvider.java).


