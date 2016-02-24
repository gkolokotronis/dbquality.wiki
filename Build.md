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