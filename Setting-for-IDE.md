## Importing Kustvakt from Git
### Eclipse
On the top right menu navigate to
File > Import > Git > Projects from Git > clone URI

<img src="https://github.com/KorAP/Kustvakt/wiki/import-from-git.png" width="450">

Fill in the form as shown in the picture above > next

Select master branch > next

Specify project directory > next

Import as general project > finish

Right click on your new Kustvakt project > Configure > Convert to Maven project


## Installing lombok 

When working with an IDE, you would probably need to install lombok manually. Please install lombok version 1.16.6. Newer versions are not compatible.

Go to the directory of your lombok.jar, e.g ```~/.m2/repository/org/projectlombok/lombok/1.16.6```

Run lombok.jar
<pre>
java -jar lombok-1.16.6.jar
</pre>

Restart your IDE and clean your project.

## Setting Annotation Processor

Kustvakt full version makes use of Java annotation processor for referencing properties of database entities. It should be set according to your IDE.

### Eclipse

Right click on your project > Java compiler > Annotation Processing 
* Enable project specific settings
* Enable annotation processing 

<img src="https://github.com/KorAP/Kustvakt/wiki/annotation-processing.png" width="700">

Annotation Processing > Factory Path
* Enable project specific settings
* Add JPA and Hibernate JPA metamodel generator jars

<img src="https://github.com/KorAP/Kustvakt/wiki/factory-path.png" width="800">

## Running Kustvakt Server
In an IDE, you can run ```KustvaktLiteServer``` or ```KustvaktServer``` as a normal Java application.