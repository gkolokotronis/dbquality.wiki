#Develop

Actually is very easy to start playing with the code. Let's see the steps:

1. [Fetch the code](https://github.com/gkolokotronis/dbquality) on your local pc.
2. Make sure you have installed Java (openjdk version 1.7.0_95 was used during the development of dbquality) and Apache Maven (version 3.0.5 was used during the development of dbquality).
3. In order to create the .project and .classpath files that are needed from Eclipse (Mars Release (4.5.0) was used during the development of dbquality) and to fetch all the .jar dependencies found in the [pom.xml](https://github.com/gkolokotronis/dbquality/blob/master/pom.xml) in your maven's local repository you need to go to the folder where you fetched the code and run the below
    
    `mvn eclipse:eclipse`
    
4. In addition you need to [download the Teradata jdbc driver](https://downloads.teradata.com/download/connectivity/jdbc-driver) and [install it on your maven local repository](https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html)

