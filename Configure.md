#Configure

Ok, now that you have [builded and packaged the code](https://github.com/gkolokotronis/dbquality/wiki/Build) let's follow the below steps before executing dbquality.

1. Copy the **dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar** file under any directory you want. 
2. Create at least one of the below and place it in whatever directory you like:
    1. [Distinct checks xml](https://github.com/gkolokotronis/dbquality/wiki/Configure#distinct-checks-xml)
    2. [Custom checks xml](https://github.com/gkolokotronis/dbquality/wiki/Configure#custom-checks-xml)
3.  Edit the [application.properties](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/application.properties) by following [the instructions on how to edit the application.properties](https://github.com/gkolokotronis/dbquality/wiki/Configure#applicationproperties) and place it under the same directory with the **dbquality-1.0-SNAPSHOT-jar-with-dependencies.jar**. 
4. Now you can move on [executing the dbquality](https://github.com/gkolokotronis/dbquality/wiki/Execute).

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
			    <name>EXTRACT_DATE</name>
			    <tableName>TEST_TABLE</tableName>
			    <databaseName>DATABASENAME</databaseName>
			    <type>DATE</type>
			    <dateFormat>yyyy-MM-dd</dateFormat>
			    <values>
				    <value>2015-12-31</value>
				    <value>2015-02-28</value>
				    <value>2015-03-31</value>
			    </values>
			    <nullable>true</nullable>
		    </column>
	    </columns>
    </distinct>

The first check will be transformed to the below SQL statement:

    SELECT DISTINCT UNIQUE_ACCOUNT_NUM 
    FROM DATABASENAME.TEST_TABLE 
    WHERE ACCOUNT_NUM > 100;

It will be expected that the result will be INTEGER values and have no NULL values because of the `<type>` and `<nullable>` tags. In addition, the result should be a subset of the `<values>` tag.

The second check will be transformed to the below SQL statement:

    SELECT DISTINCT EXTRACT_DATE 
    FROM DATABASENAME.TEST_TABLE;

It will be expected that the result will be DATE values and may have NULL values because of the `<type>` and `<nullable>` tags. Please note that if the `<type>` is DATE, then we need to have the `<dateFormat>` tag which indicates the format of the date(The `<dateFormat>` tag follows [the date and time patterns of SimpleDateFormat](https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html)).  In addition, the result should be a subset of the `<values>` tag.

    

##Custom checks xml

In this section I will describe how to create a custom check xml for the dbquality.

The custom checks xml must follow the [customchecks.xsd](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/customchecks.xsd).

Here is a sample of a custom xml:

    <?xml version="1.0" encoding="UTF-8"?>
    <custom>
	    <checks>
		    <check>
			    <checkName>TESTING_ACCOUNT_NUM_NULL_1</checkName>
			    <tableName>TEST_TABLE</tableName>
			    <databaseName>DATABASENAME</databaseName>	
			    <whereClause>WHERE ACCOUNT_NUM IS NULL</whereClause>
			    <expectedCountCheck>EQUAL_TO</expectedCountCheck>
			    <expectedCount>0</expectedCount>
		    </check>
    
		    <check>
			    <checkName>TESTING_ACCOUNT_NUM_NULL_2</checkName>
			    <tableName>TEST_TABLE</tableName>
			    <databaseName>DATABASENAME</databaseName>	
			    <whereClause>WHERE ACCOUNT_NUM IS NULL</whereClause>
			    <expectedCountCheck>GREATER_THAN_OR_EQUAL_TO</expectedCountCheck>
			    <expectedCount>0</expectedCount>
		    </check>
	    <checks>
    </custom>

The first check will be transformed to the below SQL statement:

    SELECT COUNT(*)
    FROM DATABASENAME.TEST_TABLE
    WHERE ACCOUNT_NUM IS NULL

It expects the result to be equal to zero as it can be understood from the `<expectedCountCheck>` and `<expectedCount>` tags. In case this does not validate it will provide an error message in the error log.

The second check will be transformed to the below SQL statement:

    SELECT COUNT(*)
    FROM DATABASENAME.TEST_TABLE
    WHERE ACCOUNT_NUM IS NULL
The difference with the first row lays in the expected result. This check expects the result of the SQL query to be greater than or equal to zero as it can be understood from the `<expectedCountCheck>` and `<expectedCount>` tags.


##Application.properties

In order for the dbquality to run, you need to have the [application.properties](https://github.com/gkolokotronis/dbquality/blob/master/src/main/resources/application.properties) file located in the directory of the executable jar. Let's go one by one the lines in the application.properties and explain them:

    database.type=mysql

Here you need to specify which database you are using. Valid values for now are `mysql` and `teradata` which are **case sensitive** (MYSQL, MySQL, Teradata, TERADATA etc will not work)


    teradata.username=teradata_username
    teradata.password=teradata_password
    teradata.database.url=jdbc:teradata://198.168.10.1 

In case you are using `teradata` as `database.type` then you need to enter your teradata username, password and database url in the corresponding fields. If you are using `mysql` you can skip the above.

    mysql.username=mysql_username
    mysql.password=mysql_password
    mysql.database.url=jdbc:mysql://localhost:3306

In case you are using `mysql` as `database.type` then you need to enter your mysql username, password and database url in the corresponding fields. If you are using `teradata` you can skip the above.

    checks.distinct.run=true
    checks.custom.run=true

You need to specify what checks you want to execute. Valid values are `true` or `false`. Empty value will be treated as `false`

    checks.distinct.xml.location=/home/username/distinctchecks.xml
    checks.custom.xml.location=/home/username/customchecks.xml

You need to specify the location of the [Distinct checks xml](https://github.com/gkolokotronis/dbquality/wiki/Configure#distinct-checks-xml) and the location of the [Custom checks xml](https://github.com/gkolokotronis/dbquality/wiki/Configure#custom-checks-xml). If the `checks.distinct.run` was set to `false` then you can skip the `checks.distinct.xml.location` as well. Same applies for `checks.custom.xml.location`.

    locale.country=US
    locale.language=en

You need to specify the locale settings. If you want to translate dbquality to your own language you need to create an applicationmessages_CC_LL.properties. 
CC represents the (country code)[https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2] 
LL represents the (language code)[https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes]

Let's say we added in application.properties the `locale.country=CA` (Canada) and `locale.language=fr` (French) and the default locale of our java installation is `en_US` (English and United States). The dbquality will look for the below applicationmessages.properties in the following order:

1. applicationmessages_fr_CA.properties
2. applicationmessages_fr.properties
3. applicationmessages_en_US.properties
4. applicationmessages_en.properties
5. applicationmessages.properties

It is understood that the default `applicationmessages.properties` file should always be there