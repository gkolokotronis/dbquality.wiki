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

Now check to see if the messages contain any (ERROR) messages. If the messages are too much you can check in the `logs` directory. You will find the below files:

1. dbquality.log
2. dbquality-result.log

It is suggested to check first the dbquality.log file. If there are any `(ERROR)` messages then it means something went wrong and it will also have a message stating what is the problem. If no `(ERROR)` messages are there then it means that dbquality was executed successfully. 

Once no `(ERROR)` messages are in the `dbquality.log` you should check the `dbquality-result.log`. If it is empty then it means your database passed all the checks you created. If it is not empty it means the database did not pass some of the checks. You should go and check the messages one by one and find out which checks failed to pass. An example of errors in `dbquality-result.log` can be seen below:

    19:02:50.851 (VALIDATION_ERROR) - Error on DISTINCT check 6. Cannot parse value 2016-01-06 as DATE with dateformat: dd/MM/yy Found in column: EXTRACT_DATE Table: TEST_TABLE Database: TEST_DATABASE
    19:02:50.852 (VALIDATION_ERROR) - Error on DISTINCT check 6. Cannot parse value 2016-01-06 as DATE with dateformat: dd/MM/yy Found in column: EXTRACT_DATE Table: TEST_TABLE Database: TEST_DATABASE
    19:02:50.852 (VALIDATION_ERROR) - Error on DISTINCT check 6. Value found: 2016-01-06 but expecting one of [31/12/15, 28/02/15, 31/03/15]
    19:02:50.906 (VALIDATION_ERROR) - Error on CUSTOM check TESTING_ACCOUNT_NUM_NULL3, the value: 0 needs to be GREATER_THAN 0

When you fix all the issues with your data and you need to run again the dbquality you don't need to delete the logs. dbquality will automatically rename the old logs by appending a number at the end of log files and will create new files for the new run.