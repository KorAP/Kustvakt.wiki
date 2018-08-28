Kustvakt full version uses an Sqlite database by default. For production use, it can be switched with another database, such as MySQL.

## Customizing jdbc.properties

Copy ```jdbc.properties``` from ```full/src/main/resources``` to the ```full/``` directory. 

Do not change the filename.
<pre>
cp full/src/main/resources/jdbc.properties full/
</pre>

Remove or comment the properties for Sqlite.

Uncomment the setting for MySQL. 
Customize the ```jdbc.url```, ```jdbc.username```  and ```jdbc.password``` values.

<pre>
jdbc.database=mysql
jdbc.driverClassName=com.mysql.jdbc.Driver
jdbc.url=jdbc:mysql://[hostname]:[port]/[database-name]?useSSL=false&useLegacyDatetimeCode=false&serverTimezone=UTC
jdbc.username=username
jdbc.password=password
jdbc.schemaPath=db.new-mysql, db.predefined
</pre>

```jdbc.schemaPath``` is used for database migration using Flyway and it corresponds to [Flyway locations option](https://flywaydb.org/documentation/commandline/migrate#locations). By default, the paths are interpreted as classpaths. To point to external directories, use the prefix ```filesystem```, for instance ```filesystem:sql```.

The values of ```jdbc.schemaPath``` may have been set to
include test data defined in ```full/src/main/resources/db/insert```
and some user roles defined in ```full/src/main/resources/db/predefined```. You can omit the test data by removing
 ```db.insert```.



You should ```git ignore``` this file to prevent pushing database password to github.

## Customizing Spring XML configuration

Open ```full/src/main/resource/default-config.xml```.

Search for all occurrences of ```property name="dataSource"```, for instance in

<pre>
&lt;bean id="flyway" class="org.flywaydb.core.Flyway" init-method="migrate"/&gt;
	&lt;property name="baselineOnMigrate" value="true" /&gt;
	&lt;property name="locations" value="${jdbc.schemaPath}" /&gt;
	&lt;property name="dataSource" ref="sqliteDataSource" /&gt;
&lt;/bean>
</pre>

Change the ```ref``` attribute in ```dataSource``` property to refer to the Spring bean with id ```c3p0DataSource``` for all occurrences.
<pre>
&lt;property name="dataSource" ref="c3p0DataSource" /&gt;
</pre>


While running ```KustvaktServer``` or ```Kustvakt-full-[version].jar```,
MySQL tables will be created from the SQL files in 
```full/src/main/resources/db/new-mysql``` and other paths specified in 
```jdbc.schemaPath```.
