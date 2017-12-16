Welcome to the MavenEssentials wiki!

Lifecycle phase:
validate - compile - test - package - verify - install -deploy

Environment Variables:
* * * *  JAVA_HOME C:\Program Files\Java\jdk1.8.0_131
* * * *  M2_HOME C:\Program  Files\apache-maven-3.5.0
* * * *  MAVEN_HOME C:\Program Fles\apache-maven-3.5.0
* * * *  PATH %JAVA_HOME%;%MAVEN_HOME%\bin;%M2_HOME%\bin;

```sh
$ mvn archetype:generate 
            -DgroupId=com.packt.samples 
            -DartifactId=com.packt.samples.archetype 
            -Dversion=1.0.0 
            -DinteractiveMode=false
```

This command will invoke the generate goal of the Maven archetype plugin to create a simple Java project. You will see that the following project structure is created with a sample POM file. The name of the root or the base directory is derived from the value of the artifactId parameter:


# User defined variable :

```sh
<properties>
	<spring.version>3.1.2.RELEASE</spring.version>
</properties>

<dependencies>

	<dependency>
		<groupId>org.springframework</groupId>
		<artifactId>spring-core</artifactId>
		<version>${spring.version}</version>
	</dependency>

	<dependency>
		<groupId>org.springframework</groupId>
		<artifactId>spring-context</artifactId>
		<version>${spring.version}</version>
	</dependency>

</dependencies>
```
# Difference between plugin and dependency
Consider the example of mavan-dependency-plugin, it comes both as a plugin and dependency.Basically both are jars.
* Dependency : Gets added to classpath.
* Plugin : Does not get added to classpath

# Set System Variable
```sh
 <build>
        <plugins>
            <!-- .\MavenEssentials\src\test\java\mavenvariable\TestClass.java-->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.19.1</version>
                <configuration>
                    <systemPropertyVariables>
                        <propertyName>propertyValue</propertyName> <!--Hardcoded variable : propertyName and its values:propertyValue-->
                        <browser>Chrome</browser>  <!--Harcoded variable : browser and its values:Chrome-->
                        <browserA>${mybrowser}</browserA> <!-- Variable passed at runtime : mvn clean install -Dmybrowser=helloIamCMDParameterForbrowser-->
                    </systemPropertyVariables>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

# Maven compiler
```sh
<properties>
    <maven.compiler.target>1.8</maven.compiler.target>
    <maven.compiler.source>1.8</maven.compiler.source>
</properties>
```

# OR Alternative
```sh
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.6.1</version>
            <configuration>
                <source>1.8</source>
                <target>1.8</target>
            </configuration>
        </plugin>
    </plugins>
</build>
```
# Apache Maven Assembly Plugin To Make Executable Jar

http://www.baeldung.com/executable-jar-with-maven 
```sh
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-assembly-plugin</artifactId>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>single</goal>
            </goals>
            <configuration>
                <archive>
                <manifest>
                    <mainClass>
                        org.baeldung.executable.ExecutableMavenJar
                    </mainClass>
                </manifest>
                </archive>
                <descriptorRefs>
                    <descriptorRef>jar-with-dependencies</descriptorRef>
                </descriptorRefs>
            </configuration>
        </execution>
    </executions>
</plugin>
```
# Multi module project
All the common dependencies or plugins like surefire plugin which helps run the unit test can be included in the parent POM

Parent POM
```sh
	<project xmlns="http://maven.apache.org/POM/4.0.0"  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0  http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.sonatype.mavenbook.multi</groupId>
    <artifactId>simple-parent</artifactId>
    <packaging>pom</packaging>
    <version>1.0</version>
    <name>Multi Chapter Simple Parent Project</name>

    <modules>
        <module>simple-weather</module>
        <module>simple-webapp</module>
    </modules>
	</project>
```	
Child POM
```sh
	<project xmlns="http://maven.apache.org/POM/4.0.0"  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0  http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
   
   <parent>
        <groupId>org.sonatype.mavenbook.multi</groupId>
        <artifactId>simple-parent</artifactId>
        <version>1.0</version>
    </parent>
	
    <artifactId>simple-weather</artifactId>
    <packaging>jar</packaging>
```	
Child POM
```sh
   <project xmlns="http://maven.apache.org/POM/4.0.0"  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0  http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
	<parent>
        <groupId>org.sonatype.mavenbook.multi</groupId>
        <artifactId>simple-parent</artifactId>
        <version>1.0</version>
    </parent>

    <artifactId>simple-webapp</artifactId>
    <packaging>war</packaging>
    <name>simple-webapp Maven Webapp</name>
```

# Maven Properties
```sh
${project.basedir} 
This references to the root folder of the module/project (the location where the current pom.xml file is located)
POM properties referencing useful build locations, with default values defined in the Super POM:
${project.build.directory}
This represents by default the target folder.
${project.build.outputDirectory}
This represents by default the target/classes folder.
${project.build.testOutputDirectory}
This represents by default the target/test-classes folder.
${project.build.sourceDirectory}
This represents by default the src/main/java folder.
${project.build.testSourceDirectory}
This represents by default the src/test/java folder.
```


# Dependency Scope
Dependency scope is used to limit the transitivity of a dependency, and also to affect the classpath used for various build tasks.

## There are 6 scopes available:

### compile
This is the default scope, used if none is specified. Compile dependencies are available in all classpaths of a project. Furthermore, those dependencies are propagated to dependent projects.
### provided
This is much like compile, but indicates you expect the JDK or a container to provide the dependency at runtime. For example, when building a web application for the Java Enterprise Edition, you would set the dependency on the Servlet API and related Java EE APIs to scope provided because the web container provides those classes. This scope is only available on the compilation and test classpath, and is not transitive.
### runtime
This scope indicates that the dependency is not required for compilation, but is for execution. It is in the runtime and test classpaths, but not the compile classpath.
### test
This scope indicates that the dependency is not required for normal use of the application, and is only available for the test compilation and execution phases. This scope is not transitive.
### system
This scope is similar to provided except that you have to provide the JAR which contains it explicitly. The artifact is always available and is not looked up in a repository.
### import (only available in Maven 2.0.9 or later)
This scope is only supported on a dependency of type pom in the <dependencyManagement> section. It indicates the dependency to be replaced with the effective list of dependencies in the specified POM's <dependencyManagement> section. Since they are replaced, dependencies with a scope of import do not actually participate in limiting the transitivity of a dependency.

e.g. 
```sh
<!-- https://mvnrepository.com/artifact/junit/junit -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.4</version>
    <scope>test</scope>
</dependency>
```
# Maven Plugin List 
https://maven.apache.org/plugins/

# Get rid of unused dependencies
Simply add below plugin
```sh
 <build>
        <plugins>
            
            <plugin>
                <artifactId>maven-dependency-plugin</artifactId>
                <version>3.0.1</version>
            </plugin>
        </plugins>
    </build>
```
Now trigger below
```sh
mvn dependency:analyze
mvn dependency:analyze-report -The report will be in the target folder dependency-analysis.html

```
You will get the warnings for unused dependency.
```sh
[INFO] --- maven-dependency-plugin:2.0:analyze (default-cli) @ TestTrialMAven ---
[WARNING] Unused declared dependencies found:
[WARNING]    org.springframework.boot:spring-boot-starter-test:jar:1.5.3.RELEASE:test
[WARNING]    org.springframework.boot:spring-boot-starter:jar:1.5.3.RELEASE:compile
[WARNING]    com.jcraft:jsch:jar:0.1.54:compile
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 2.052 s
[INFO] Finished at: 2017-06-14T17:23:44+05:30
[INFO] Final Memory: 19M/309M
[INFO] ------------------------------------------------------------------------

```
# Using SNAPSHOT versioning during the development
* You should use the SNAPSHOT qualifier for the artifacts produced by your project if those are still under development and deployed regularly to a Maven snapshot repository. 
* If the version to be released is 1.7.0, then you should use the version 1.7.0-SNAPSHOT while it's under development. Maven treats the version SNAPSHOT in a special manner. 
* If you try to deploy 1.7.0-SNAPSHOT into a repository, Maven will first expand the SNAPSHOT qualifier into a date and time value in UTC (Coordinated Universal Time). 
* If the date/time at the time of deployment is 10.30 AM, November 10th, 2014, then the SNAPSHOT qualifier will be replaced with 20141110-103005-1, and the artifact will be deployed with the version 1.7.0-20141110-103005-1.

# How to Debug a Test Run with Maven
* https://doc.nuxeo.com/corg/how-to-debug-a-test-run-with-maven/
* http://maven.apache.org/surefire/maven-surefire-plugin/examples/debugging.html

# How to pass a DEV.properties OR QA.properties OR UAT.properties through maven
* Simply set a system variable in the pom (discussed above in the wiki) : <env>${myenv}</env>.
* Pass the variable value through command line : mvn clean install -Dmyenv=QA.
* Through JAVA program fetch the system property of myenv and process the desired property file.

# Apache Maven CheckStyle plugin
POM.xml Configuration : Plugin to be added at build phase

```sh
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-checkstyle-plugin</artifactId>
            <version>2.17</version>
            <executions>
                <execution>
                    <phase>process-sources</phase>
                    <goals>
                        <goal>check</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <configLocation>checkstyle.xml</configLocation> 
                <consoleOutput>true</consoleOutput>
                <failsOnError>true</failsOnError>
                <failOnViolation>true</failOnViolation>
                <violationSeverity>warning</violationSeverity>
            </configuration>
        </plugin>
    </plugins>
</build>
```

 

# To generate the html report locally
```sh
mvn checkstyle:checkstyle
```
* http://checkstyle.sourceforge.net/checks.html 