### **  WARNING: The task in this page is not maintained continuously and may contain obsolete information.

Kustvakt uses SQLite by default, that can be changed with another database, such as MySQL.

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
jdbc.schemaPath=db/mysql, db/predefined
</pre>

```jdbc.schemaPath``` is used for database migration using Flyway and it corresponds to [Flyway locations option](https://flywaydb.org/documentation/configuration/parameters/locations). By default, the paths are interpreted as classpaths. To point to external directories, use the prefix ```filesystem```, for instance ```filesystem:sql```.

The values of ```jdbc.schemaPath``` may have been set to
include test data defined in ```full/src/main/resources/db/test```
and some user roles defined in ```full/src/main/resources/db/predefined```. You can omit the test data by removing
 ```db/test```.



You should ```git ignore``` this file to prevent pushing database password to github.

## Customizing Spring XML configuration

Open ```full/src/main/resource/default-config.xml```.

Search for all occurrences of ```property name="dataSource"```, for instance in

<pre>
&lt;bean id="entityManagerFactory"
    class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean" depends-on="flyway"&gt;
    &lt;property name="dataSource" ref="sqliteDataSource"/&gt;
&lt;/bean&gt;
</pre>

Change the ```ref``` attribute in ```dataSource``` property to refer to the Spring bean with id ```c3p0DataSource``` for all occurrences.
<pre>
&lt;property name="dataSource" ref="c3p0DataSource" /&gt;
</pre>


While running ```KustvaktServer``` or ```Kustvakt-full-[version].jar```,
MySQL tables will be created from the SQL files in 
```full/src/main/resources/db/mysql``` and other paths specified in 
```jdbc.schemaPath```.
