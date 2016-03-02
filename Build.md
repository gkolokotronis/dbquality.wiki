# Build

First of all dbquality was developed and tested using:
- Java openjdk version 1.7.0_95 
- Apache Maven 3.0.5

In order to build the code you need to first download the code. Then you can simply go to the root directory of the folder and execute the below:

    mvn compile

In order to package the .class files into an executable .jar then you can simply use the below:

    mvn package

You can also combine both commands by using

    mvn compile package

After building the code, a folder named **target** will be created and inside you will find a file named **dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar**. Congratulations, you now have the dbquality executable.

Now let's [see what configuration is needed prior executing the jar](https://github.com/gkolokotronis/dbquality/wiki/Configure).