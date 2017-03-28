

#### AWS Native Cloud support for QBit Microservices 

## Cloudwatch integration
* Cloudwatch Alerts if microservice is down / QBit Health checks    A
* Cloudwatch metrics / QBit metrics integration                     A
* Cloudwatch logging / Low-level queues and then a slfj to CloudWatch logging integration  A

## ELB
* When deploying from gradle configure ELB for microservices C
* CloudFormation scripts that form cluster of QBit services which have an ELB B

## IAM 
* When deploying from gradle configure IAM role for microservices for ECS B
* When deploying from gradle configure IAM role for microservices for EC2 B

## Databases

### Aurora 
* Setup config a sample C

### DynamoDB
* Setup config a sample B

### ElasticCache
* Memcached TBD (groovy launch, IAM, whatever)
* Redis TBD (groovy launch, IAM, whatever)

## Messaging

### SQS
* QBit Method calls over SQS AWS queue (like JMS Queue)
* Groovy to do IAM config for SQS
* Adapter to QBit Queue
* Integration with QBit event system ?


### SNS
* Integration with QBit event system 



