# Configure maven project

## Add dependency to your project's pom 

Add this dependency to your pom:
```
<dependency>
     <groupId>ninja.fido.config</groupId>
     <artifactId>core</artifactId>
     <version>1.0-SNAPSHOT</version>
</dependency>
```
## Add repository to your project's pom 
Because the FutureConfig library is not released yet, you have to add the maven central snapshot repository to your projects pom like this:

```
<repositories>
    <repository>
        <id>ossrhs</id>
        <name>Maven central snapshot repository</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
    </repository>
</repositories>
```
## Add path to config file to pom:
```
<properties>
    <config.path>/path/to/config/file/configFileName.cfg</config.path>
</properties>
```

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