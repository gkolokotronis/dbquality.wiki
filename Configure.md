#Configure

Ok, now that you have [builded and packaged the code](https://github.com/gkolokotronis/dbquality/wiki/Build) let's see what else you need before executing dbquality.

After building the code, a folder named **target** will be created and inside you will find a file named **dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar**

Copy this .jar file under any directory you want. Copy and paste the [application.properties](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/application.properties) file under the same directory. Edit the application.properties file in order to match your details (I believe every property is self explanatory and I do not need to comment on each one).

##Distinct checks xml

In this section I will describe how to create a distinct check xml for the dbquality.

The distinct checks xml must follow the [distinctchecks.xsd](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/distinctchecks.xsd).

Here is a sample of a distinct xml:


##Custom checks xml

In this section I will describe how to create a custom check xml for the dbquality.

The custom checks xml must follow the [customchecks.xsd](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/customchecks.xsd).

Here is a sample of a distinct xml:
