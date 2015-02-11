This Rough Cut extends these example on the event bus: [Rough Cut: Working with event bus for QBit the microservice engine](https://github.com/advantageous/qbit/wiki/%5BRough-Cut%5D-Working-with-event-bus-for-QBit-the-microservice-engine), [Rough Cut: Working with private event bus for inproc microservices](https://github.com/advantageous/qbit/wiki/%5BRough-Cut%5D-Working-with-private-event-bus-for-inproc-microservices).


Tutorials are classified:
* Rough Cut - little instruction assumes you know QBit basics are pick on the uptake
* Quick Start - Code centric tutorial focusing more on code then explanation
* Detailed Tutorial - A lot of theory, explanation and background with some hand holding.

Rough cuts will one day be a Quick Start or even a Detailed Tutorial, but right now. It is documentation. 

In the last example we used the event bus to "call" OnEvent methods on other services - sort of. We had to employ an event manager, and even though it was our event manager interface, we had weird method names to use like send and sendArray. Also we had to pass around event channel names which felt icky. It all worked fine, but wouldn't it be nice to not have our code tied to an event manager per se. We can still have callbacks/events, which just don't need to know that we are using an event manager.

In this example, we are going to do things a bit different. We are going to define a strong typed, abstraction over our use of the event manager.


#### Strongly typed interface to event manager

```java
    interface EmployeeEventManager {

        @EventChannel(NEW_HIRE_CHANNEL)
        void sendNewEmployee(Employee employee);


        @EventChannel(NEW_HIRE_CHANNEL)
        void sendSalaryChange(Employee employee, int newSalary);

    }
```

Now we are sending out events with methods that abstract our use of an event manager. 


#### Using Strongly typed interface to event manager

```java
    public static class EmployeeHiringService {

        final EmployeeEventManager eventManager;// <----------- Notice we use 
                                                // EmployeeEventManager which is strongly typed

        public EmployeeHiringService (
                       final EmployeeEventManager employeeEventManager) {// <-----------
            this.eventManager = employeeEventManager;
        }

        @QueueCallback(QueueCallbackType.EMPTY)
        private void noMoreRequests() {
            flushServiceProxy(eventManager);
        }

        @QueueCallback(QueueCallbackType.LIMIT)
        private void hitLimitOfRequests() {
            flushServiceProxy(eventManager);
        }

        public void hireEmployee(final Employee employee) {

            int salary = 100;
            System.out.printf("Hired employee %s\n", employee);

            //Does stuff to hire employee


            eventManager.sendNewEmployee( employee); // <------------------ 
                                                     //  Strongly typed method call
            eventManager.sendSalaryChange( employee, salary );// <------------------ 
                                                              // Strongly typed method call

        }

    }
```

#### To wire this in do this 

```java

        /* Get an eventBusProxyCreator which can create strongly typed event interface. */
        final EventBusProxyCreator eventBusProxyCreator = QBit.factory().eventBusProxyCreator();

        /* Create a strongly typed proxy to the event manager. */
        final EmployeeEventManager employeeEventManager =
                eventBusProxyCreator.createProxy(privateEventBus, EmployeeEventManager.class);


        /*
        Create your EmployeeHiringService but this time pass strongly typed,  private event bus.
         */
        EmployeeHiringService employeeHiring = new EmployeeHiringService(employeeEventManager);


        /** Employee hiring service. */
        Service employeeHiringService = serviceBuilder()
                .setServiceObject(employeeHiring)
                .setInvokeDynamic(false).build();
      

        /* Now wire in the event bus so it can fire events into the service queues. */
        privateEventBus.joinService(payrollService);
        privateEventBus.joinService(employeeBenefitsService);
        privateEventBus.joinService(volunteeringService);


        privateEventBusService.start();
        employeeHiringService.start();

        /** Now the service proxy like before. */
        EmployeeHiringServiceClient employeeHiringServiceClientProxy =
                employeeHiringService.createProxy(EmployeeHiringServiceClient.class);

        /** Call the hireEmployee method which triggers the other events. */
        employeeHiringServiceClientProxy.hireEmployee(new Employee("Rick", 1));

```


I also included strongly typed (no magic method) queue listener callbacks. 

```java
        @QueueCallback(QueueCallbackType.EMPTY)
        private void noMoreRequests() {
            flushServiceProxy(eventManager);
        }

        @QueueCallback(QueueCallbackType.LIMIT)
        private void hitLimitOfRequests() {
            flushServiceProxy(eventManager);
        }

```

As before and always, you can use your own annotations and enums or use the ones that ship with QBit.


Now we can have a service that can have 0 tie to QBit. You could with some elbow grease use your implementation in Akka and QBit. I hate framework tie-in which is why QBit is a lib not a framework. Use it how, when you want. 