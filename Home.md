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

# Multi module project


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