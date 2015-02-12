The name system event manager sounds scary. 
It seems like this might be a container or something. 
It is not. 

A SystemManager is a manager that manages the start and shutdown of QBit Services, Servers, and Queues.
You register the top level areas in your module. Then you await their being shutdown.

Let's say we have a series of services.

```java

   public class EmployeeHiringService {

        final EmployeeEventManager eventManager;

        public EmployeeHiringService (final EmployeeEventManager employeeEventManager) {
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


            eventManager.sendNewEmployee( employee);
            eventManager.sendSalaryChangeEvent( employee, salary );


        }

    }



    public class BenefitsService {

        @OnEvent(NEW_HIRE_CHANNEL)
        public void enroll(final Employee employee) {

            System.out.printf("Employee enrolled into benefits system employee %s %d\n",
                    employee.getFirstName(), employee.getEmployeeId());

        }

    }

    public class VolunteerService {

        @OnEvent(NEW_HIRE_CHANNEL)
        public void invite(final Employee employee) {

            System.out.printf("Employee will be invited to the community outreach program %s %d\n",
                    employee.getFirstName(), employee.getEmployeeId());

        }

    }


    public class PayrollService {

        @OnEvent(PAYROLL_ADJUSTMENT_CHANNEL)
        public void addEmployeeToPayroll(final Employee employee, int salary) {

            System.out.printf("Employee added to payroll  %s %d %d\n",
                    employee.getFirstName(), employee.getEmployeeId(), salary);

        }

    }

```

Now we want to wire them up and start them. We could use builders. Wire each one. Then start them individually. But let's say we want to integrate them with Vertx or Spring or Guice or a Servlet container. Then what? We will want to listen for the lifecycle events of those frameworks and shutdown our services cleanly when we are done with them.


First we create an event manager and associate that event manager with a builder like so:
```java

        final QBitSystemManager systemManager = new QBitSystemManager(); //<-----

        ServiceBuilder serviceBuilder = serviceBuilder()
                .setSystemManager(systemManager)             //<---------
                .setInvokeDynamic(false);

```

Now we use this builder to build services that are going to be started and stopped together.

```java

        /* Create a service queue for this event bus. */
        Service privateEventBusService = 
                    serviceBuilder.build(privateEventBus); //use builder

        /** Employee hiring service. */
        Service employeeHiringService = 
                    serviceBuilder.build(employeeHiring);

        /** Payroll service */
        Service payrollService = 
                     serviceBuilder.build(payroll);

        /** Employee Benefits service. */
        Service employeeBenefitsService = 
                     serviceBuilder.build(benefits);

        /* Community outreach program. */
        Service volunteeringService = 
                     serviceBuilder.build(volunteering);
```


