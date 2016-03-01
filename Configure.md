#Configure

Ok, now that you have [builded and packaged the code](https://github.com/gkolokotronis/dbquality/wiki/Build) let's see what else you need before executing dbquality.

After building the code, a folder named **target** will be created and inside you will find a file named **dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar**

Copy this .jar file under any directory you want. Copy and paste the [application.properties](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/application.properties) file under the same directory. Edit the application.properties file in order to match your details (I believe every property is self explanatory and I do not need to comment on each one).

##Distinct checks xml

In this section I will describe how to create a distinct check xml for the dbquality.

The distinct checks xml must follow the [distinctchecks.xsd](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/distinctchecks.xsd).

Here is a sample of a distinct xml:

    <?xml version="1.0" encoding="UTF-8"?>
    <distinct>
	    <columns>
		    <column>
			    <id>1</id>
			    <name>UNIQUE_ACCOUNT_NUM</name>
			    <tableName>TEST_TABLE</tableName>
			    <databaseName>DATABASENAME</databaseName>
			    <type>INTEGER</type>
			    <values>
				    <value>1</value>
				    <value>2</value>
				    <value>3</value>
			    </values>
			    <nullable>false</nullable>
			    <whereClause>WHERE ACCOUNT_NUM > 100</whereClause>
		    </column>
					
		    <column>
			    <id>2</id>
			    <name>ACCOUNT_NUM</name>
			    <tableName>TEST_TABLE</tableName>
			    <databaseName>U_GEORGIOS</databaseName>
			    <type>VARCHAR</type>
			    <values>
				    <value>1</value>
				    <value>2</value>
				    <value>3</value>
			    </values>
			    <nullable>false</nullable>
		    </column>
	    </columns>
    </distinct>

The first check will translate to the below SQL statement:

    SELECT DISTINCT UNIQUE_ACCOUNT_NUM FROM DATABASENAME.TEST_TABLE WHERE ACCOUNT_NUM > 100;

It will be expected that the result will be Integer values and have no NULL values because of the <type> and <nullable> tags. In addition, the result should be a subset of the <values> tag.

##Custom checks xml

In this section I will describe how to create a custom check xml for the dbquality.

The custom checks xml must follow the [customchecks.xsd](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/customchecks.xsd).

Here is a sample of a distinct xml: