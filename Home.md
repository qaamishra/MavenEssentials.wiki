Welcome to the MavenEssentials wiki!

Lifecycle phase:
validate - compile - test - package - verify - install -deploy

Environment Variables:
* * * *  JAVA_HOME C:\Program Files\Java\jdk1.8.0_131
* * * *  M2_HOME C:\Program  Files\apache-maven-3.5.0
* * * *  MAVEN_HOME C:\Program Fles\apache-maven-3.5.0
* * * *  PATH %JAVA_HOME%;%MAVEN_HOME%\bin;%M2_HOME%\bin;

````$ mvn archetype:generate ````
            ````-DgroupId=com.packt.samples  ````
            ````-DartifactId=com.packt.samples.archetype ````
            ````-Dversion=1.0.0 ````
            ````-DinteractiveMode=false````

This command will invoke the generate goal of the Maven archetype plugin to create a simple Java project. You will see that the following project structure is created with a sample POM file. The name of the root or the base directory is derived from the value of the artifactId parameter:


# User defined variable :

`<properties>`
	`<spring.version>3.1.2.RELEASE</spring.version>`
`</properties>`

`<dependencies>`

	`<dependency>`
		`<groupId>org.springframework</groupId>`
		`<artifactId>spring-core</artifactId>`
		`<version>${spring.version}</version>`
	`</dependency>`

	`<dependency>`
		`<groupId>org.springframework</groupId>`
		`<artifactId>spring-context</artifactId>`
		`<version>${spring.version}</version>`
	`</dependency>`

`</dependencies>`

# Maven compiler
`<properties>`
    `<maven.compiler.target>1.8</maven.compiler.target>`
    `<maven.compiler.source>1.8</maven.compiler.source>`
`</properties>`

# OR Alternative
`<build>`
    `<plugins>`
        `<plugin>`
            `<groupId>org.apache.maven.plugins</groupId>`
            `<artifactId>maven-compiler-plugin</artifactId>`
            `<version>3.6.1</version>`
            `<configuration>`
                `<source>1.8</source>`
                `<target>1.8</target>`
            `</configuration>`
        `</plugin>`
    `</plugins>`
`</build>`