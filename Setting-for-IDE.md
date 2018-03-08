# Installing lombok 

When working with an IDE, you would probably need to install lombok manually.

Go to the directory of your lombok.jar, e.g ```~/.m2/repository/org/projectlombok/lombok/1.16.6```

Run lombok.jar
<pre>
java -jar lombok-1.16.6.jar
</pre>

Restart your IDE and clean your project.

# Customizing Kustvakt configuration

Copy ```kustvakt.conf``` or ```kustvakt-lite.conf``` from  ```src/main/resources``` to the ```full/``` or ```lite/``` folder. 

Now, you can customize the properties in the configuration file.

# Running Kustvakt Server
In an IDE, you can run ```KustvaktLiteServer``` or ```KustvaktServer``` as a normal Java application.