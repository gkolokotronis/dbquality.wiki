#Configure

Ok, now that you have [builded and packaged the code](https://github.com/gkolokotronis/dbquality/wiki/Build) let's see what else you need before executing dbquality.

After building the code, a folder named **target** will be created and inside you will find a file named **dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar**

Copy this .jar file under any directory you want. Copy and paste the [application.properties](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/application.properties) file under the same directory.

Edit the application.properties file in order to look like the example below (I believe every property is self explanatory and I do not need to comment on each one):

    ############################################################################
    # All the below fields are mandatory
    # please provide them correctly since no validation is made on these fields
    ############################################################################
    
    #database to use (valid values teradata, mysql) *case sensitive*
    database.type=teradata
    
    #Teradata info
    teradata.username=username
    teradata.password=password
    teradata.database.url=jdbc:teradata://198.168.10.1

    #MySQL info
    mysql.username=mysql_username
    mysql.password=mysql_password
    mysql.database.url=jdbc:mysql://localhost:3306
    
    #checks to run (true of false, if empty then will be considered as null)
    checks.distinct.run=true
    checks.custom.run=true
    
    #checks location
    checks.distinct.xml.location=/home/user1/workspace/dbquality/checks/distinctchecks.xml
    checks.custom.xml.location=/home/user1/workspace/dbquality/checks/customchecks.xml

##Distinct checks xml

In this section I will describe how to create a distinct check xml for the dbquality.

##Custom checks xml

In this section I will describe how to create a custom check xml for the dbquality.