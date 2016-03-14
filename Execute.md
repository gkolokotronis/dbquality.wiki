# Execute

Once you have  [builded and packaged the code](https://github.com/gkolokotronis/dbquality/wiki/Build) and [made all the configurations](https://github.com/gkolokotronis/dbquality/wiki/Configure) let's see how to run and check the results of dbquality.

So by now, you will have:

1. dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar
2. Distinct checks xml file
3. Custom checks xml file 
4. application.properties file

Copy the jar and the application.properties file in the same folder. Open the terminal and run the following:

    java -jar dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar

If you did not change anything in the (log4j2.xml)[https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/log4j2.xml](which I do not suggest if you don't know what you are doing) it will start printing some messages like the ones shown below:

    19:02:49.841 (INFO ) - Application Started
    19:02:49.851 (INFO ) - Checking if file application.properties exists
    19:02:49.865 (INFO ) - Started working on distinct checks
    ...
    19:02:50.908 (INFO ) - Application Ended

Now check to see if the messages contain any (ERROR) messages. If the messages are too much you can check in the 'logs


