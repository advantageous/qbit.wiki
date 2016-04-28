## QBit Microservices Lib 1.6.0.RELEASE

* [689](https://github.com/advantageous/qbit/issues/689) Fixed issue where admin health check was returning the wrong HTTP stats code (we have another health check that we use that was returning the right code.).
* [687](https://github.com/advantageous/qbit/issues/687) You can now register `QueueCallbackHandler`s with serviceEndpoints, serviceQueues and serviceBundles. You can also register `QueueCallbackHandler`s when you register a service with the `ManagedServiceBuilder`. This allows you to get rid of `@QueueCallback` annotation. 
* [686](https://github.com/advantageous/qbit/issues/686) see 687 (for serviceQueue).
* [684](https://github.com/advantageous/qbit/issues/684) see 687 (for ManagedServiceBuilder)
* [691](https://github.com/advantageous/qbit/issues/691) Improvement on `ServiceManagementBundle`.
* [683](https://github.com/advantageous/qbit/issues/683) Adopt [Metrik](https://github.com/advantageous/metrik) interface for gathering microservice KPIs
* [692](https://github.com/advantageous/qbit/issues/692) Create common facade for stats, KPI, health checks, to get rid of boiler plate code.
