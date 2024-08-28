# Creating a New Project
Use the `mvn archetype:generate` command to create a new project from an archetype template. This command prompts you to specify the groupId, artifactId, and version of your project, which are key identifiers in Maven’s convention. For example: 

```
mvn archetype:generate -DgroupId=**com.example** -DartifactId=**my-app** -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

# Running Tests
Execute mvn test to run the unit tests specified in your project using a suitable testing framework like JUnit. Maven automatically runs tests found in the src/test directory.

```
mvn test
```

# Packaging the Project
To package your project into a JAR file, use mvn package. This command compiles your project and packages the compiled code along with any resources into a JAR file within the target directory. 

```
mvn package
```

# Cleaning the Project
Clean your project with mvn clean to remove the target directory, which contains all the build files, ensuring a fresh start for the next build. 

```
mvn clean
```

