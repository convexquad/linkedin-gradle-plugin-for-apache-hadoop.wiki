#### Azkaban Features
The Hadoop Plugin comes with a task to compile the Hadoop DSL into job files for Azkaban.

**(Since version 0.3.9)** If for some reason you need to disable the Azkaban Plugin, you can pass `-PdisableAzkabanPlugin` on the Gradle command line or add `disableAzkabanPlugin=true` to your `gradle.properties` file.

##### Azkaban Tasks
###### gradle buildAzkabanFlows
The Plugin has one Azkaban-related task. This task compiles the Hadoop DSL into Azkaban job files. Generally, one of your build steps should depend on this task (for example, the task that builds the Azkaban zip).

In a Hadoop Plugin project, you might have:
```
apply plugin: 'java'
 
// This file contains the Hadoop DSL and applies the Hadoop Plugin. You will often have your Hadoop DSL code in its own file.
apply from: 'src/main/gradle/workflows.gradle'
 
// This causes the build task to depend on the Hadoop Plugin buildAzkabanFlows task. This will build the DSL and then your project.
build.dependsOn buildAzkabanFlows
```