# Configure maven project

## Add dependency to your project's pom 

Add this dependency to your pom:
```
<dependency>
     <groupId>ninja.fido.config</groupId>
     <artifactId>core</artifactId>
     <version>1.0-SNAPSHOT</version>
</dependency>

## add config location file to the resource root folder
Add file named config-location.txt to `src/main/resources` folder of your project. File should contain exactly one line:

```
${config.path}
```

## Turn on resource filtering in pom:
To turn on resource filtering, add this to the build section:

```
<resources>
    <resource>
	<directory>src/main/resources</directory>
	<filtering>true</filtering>
    </resource>
</resources>
```

# Configure your java project
## Add import 
```
import ninja.fido.config.Configuration;
```

## Load configuration:
```
Config config = Configuration.load(new Config());
```

# build your project
Use your IDE build functionality or run `mvn compile`