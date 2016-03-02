#Develop

Actually is very easy to start playing with the code. Let's see the steps:

1. [Fetch the code](https://github.com/gkolokotronis/dbquality) on your local pc.
2. Make sure you have installed Java (openjdk version 1.7.0_95 was used during the development of dbquality) and Apache Maven (version 3.0.5 was used during the development of dbquality).
3. You need to [download the Teradata jdbc driver](https://downloads.teradata.com/download/connectivity/jdbc-driver)(version 15.00.00.30 is used for the development of dbquality) and [install it on your maven local repository](https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html). It is suggested that you download the 15.00.00.xx driver where xx equals to 30 or greater. If the version you downloaded is different than 15.00.00.30 then you need to change the [pom.xml](https://github.com/gkolokotronis/dbquality/blob/master/pom.xml) accordingly in order to successfully run the next step.
4. In order to create the .project and .classpath files that are needed from Eclipse ( Mars Release (4.5.0) was used during the development of dbquality) and to fetch all the .jar dependencies found in the [pom.xml](https://github.com/gkolokotronis/dbquality/blob/master/pom.xml) in your maven's local repository you need to go to the folder where you fetched the code and run the below:
    
    `mvn eclipse:eclipse`
    
5. Start Eclipse and import the project.
6. Now you can start editing the code.
7. In order to run and/or debug the program you will need to put the [application.properties](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/application.properties) file in the root of the folder where the code was copied.