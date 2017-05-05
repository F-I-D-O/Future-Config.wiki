
# Add path to the config file to pom:
```
<properties>
    <config.path>/path/to/config/file/configFileName.cfg</config.path>
</properties>
```

# Add config plugin to your project's pom plugins section:
```
<plugins>
    <plugin>
	<groupId>ninja.fido.config</groupId>
	<artifactId>config-maven-plugin</artifactId>
	<version>1.0-SNAPSHOT</version>
	<executions>
	    <execution>
		<phase>generate-sources</phase>
		<goals>
		    <goal>build-config</goal>
		</goals>
	    </execution>
	</executions>
	<configuration>
	    <path>${config.path}</path>
	</configuration>
    </plugin>
</plugins>
```

# build your project
Use your IDE build functionality or run `mvn compile`