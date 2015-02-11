This Rough Cut extends these example on the event bus: [Rough Cut: Working with event bus for QBit the microservice engine](https://github.com/advantageous/qbit/wiki/%5BRough-Cut%5D-Working-with-event-bus-for-QBit-the-microservice-engine), [Rough Cut: Working with private event bus for inproc microservices](https://github.com/advantageous/qbit/wiki/%5BRough-Cut%5D-Working-with-private-event-bus-for-inproc-microservices).


Tutorials are classified:
* Rough Cut - little instruction assumes you know QBit basics are pick on the uptake
* Quick Start - Code centric tutorial focusing more on code then explanation
* Detailed Tutorial - A lot of theory, explanation and background with some hand holding.

Rough cuts will one day be a Quick Start or even a Detailed Tutorial, but right now. It is documentation. 

In the last example we used the event bus to "call" OnEvent methods on other services - sort of. We had to employ an event manager, and even though it was our event manager interface, we had weird method names to use like send and sendArray. Also we had to pass around event channel names which felt icky. It all worked fine, but wouldn't it be nice to not have our code tied to an event manager per se. We can still have callbacks/events, which just don't need to know that we are using an event manager.

In this example, we are going to do things a bit different. We are going to define a strong typed, abstraction over our use of the event manager.

```java
    interface EmployeeEventManager {

        @EventChannel(NEW_HIRE_CHANNEL)
        void sendNewEmployee(Employee employee);


        @EventChannel(NEW_HIRE_CHANNEL)
        void sendSalaryChange(Employee employee, int newSalary);

    }
```

Now we are sending out events with methods that abstract our use of an event manager. 

```java
    public static class EmployeeHiringService {

        final EmployeeEventManager eventManager;// <----------- Notice we use 
                                                // EmployeeEventManager which is strongly typed

        public EmployeeHiringService (final EmployeeEventManager employeeEventManager) {// <-----------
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


            eventManager.sendNewEmployee( employee); //<------------------ Strongly typed method call
            eventManager.sendSalaryChange( employee, salary );//<------------------ Strongly typed method call

        }

    }
```
