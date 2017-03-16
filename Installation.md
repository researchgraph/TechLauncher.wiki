## Overview
Virtual Control for Research Graph is in the form of a plugin for [Gephi](https://gephi.org/).<br/>
After we publish it, you can directly download from Gephi Plugins Market.<br/>
For now and for development purpose, you can run the source code in following steps.
_ * Project support Windows/MacOS/Linux, not running in virtual machine due to OpenGL issue._


## Steps

### Clone the Repo

```
git clone git@github.com:researchgraph/TechLauncher-Gephi-Plugin.git
```

### Download LeapMotion SDK
```
https://developer.leapmotion.com/sdk/v2
```

### Add LeapMotion SDK to Maven
```
mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file \
 -Dfile=PATH_TO_JAR \
 -DgroupId=com.leapmotion.leap -DartifactId=leapMotion \
 -Dversion=1.0.0 -Dpackaging=jar
```
_ * run as a single command in CLI, replace PATH_TO_JAR with the path to LeapJava.jar downloaded from second step_

### Add LeapMotion SDK to JVM lib
Copy corresponding SDK contents to JVM lib
```
* Windows
x86 or x64 folder - C:\Program Files\Java\jdk1.8.0_121\jre\lib
* MacOS
LeapJava.jar libLeapJava.dylib libLeap.dylib - /Library/Java/JavaVirtualMachines/jdk1.8.0_121.jdk/Contents/Home/jre/lib
* Linux
LeapJava.jar libLeapJava.dylib libLeap.dylib - /usr/lib/jvm/java-8-openjdk-amd64/jre/lib
```
_ * replace jdk path with your actual installed path_

### Build the project
```
mvn clean package
```

### Run built Gephi with Plugin
```
mvn org.gephi:gephi-maven-plugin:run
```
_* In Gephi, when you navigate to Tools > Plugins you should see ResearchGraph plugin listed in Installed._