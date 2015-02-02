
##Performance testing for REST

QBit is similar to an actor model. QBit is actually an active object model.
The QBit services currently sit behind a queue. Calls are queued to the service, and
return messages are sent on a return queue. The programming model looks similar to 
Spring MVC, but it is actually a different model. However, it is still important
to show how QBit does against Spring MVC / Spring Boot. 
This comparison is not a true apples to apples comparison. 
It is not meant to upset anyone in the Spring MVC community.

## Server specifications

For this test, we are using a c3.8xlarge, which is an Amazon EC2 instance with 32 CPUs and 60 GB of memory. 

## Steps to reproduce this test

### Step 1: Create a server instance in Amazon EC2 and download the pem file for the server. For this experiment use Amazon Linux which is a CentOS fork.

### Step 2: Change the file permissions on your pem file

```bash
$ chmod 400 loadtestingqbit.pem 
```

### Step 3: Login to new server instance

```bash
$ ssh -i loadtestingqbit.pem ec2-user@ec2-54-189-122-32.us-west-2.compute.amazonaws.com

```

### Step 4: Install Java 8

```
$ sudo yum install  java-1.8.0-openjdk-devel -y
```

Edit .bashrc and set Java home to Java 8

```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
```


Then
```
source ~/.bashrc
```

### Step 5: Install git

```
$  sudo yum install -y git
```

### Step 6: Install maven

```
$ wget http://mirror.symnds.com/software/Apache/maven/maven-3/3.2.5/binaries/apache-maven-3.2.5-bin.tar.gz
$ tar zxvf apache-maven-3.2.5-bin.tar.gz 
$ sudo mv apache-maven-3.2.5 /usr/local/
$ sudo ln -s /usr/local/apache-maven-3.2.5/ /usr/local/maven

```

Next add the env variables to your ~/.bashrc file

```
export M2_HOME=/usr/local/maven
export M2=$M2_HOME/bin 
export PATH=$M2:$PATH
```

Then
```
source ~/.bashrc
```

Lastly

```
$ mvn -version
Apache Maven 3.2.5 (12a6b3acb947671f09b81f49094c53f426d8cea1; 2014-12-14T17:29:23+00:00)
Maven home: /usr/local/maven
Java version: 1.8.0_31, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.5.amzn1.x86_64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.14.27-25.47.amzn1.x86_64", arch: "amd64", family: "unix"

```

If you have done everything correctly, maven should be pointing to JDK 1.8.


