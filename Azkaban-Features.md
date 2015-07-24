#### Azkaban Features
The Hadoop Plugin comes with tasks to compile the Hadoop DSL into job files for Azkaban and to upload zip files to Azkaban.

**(Since version 0.3.9)** If for some reason you need to disable the Azkaban Plugin, you can pass `-PdisableAzkabanPlugin` on the Gradle command line or add `disableAzkabanPlugin=true` to your `gradle.properties` file.

##### Azkaban Tasks
###### gradle buildAzkabanFlows
This task compiles the Hadoop DSL into Azkaban job files. Generally, one of your build steps should depend on this task (for example, the task that builds the Azkaban zip).

In a Hadoop Plugin project, you might have:
```
apply plugin: 'java'
 
// This file contains the Hadoop DSL and applies the Hadoop Plugin. You will often have your Hadoop DSL code in its own file.
apply from: 'src/main/gradle/workflows.gradle'
 
// This causes the build task to depend on the Hadoop Plugin buildAzkabanFlows task. This will build the DSL and then your project.
build.dependsOn buildAzkabanFlows
```

###### gradle writeAzkabanPluginJson
**(Since version 0.5.14 - Contributed by Akshay Rai from the LinkedIn Hadoop Dev India Team)** This task will write a default .azkabanPlugin.json file to your project directory. You can then edit this file to be able to use the azkabanUpload task. You should add this file to your project's .gitignore so that each developer on your team can have their own copy. This file has the following format:
```
{
    "azkabanUrl": "https://eat1-nertzaz01.grid.linkedin.com:8443/",
    "azkabanProjName": "abain-hello-pig-azkaban",
    "azkabanZipTask": "azkabanHadoopZip",
    "azkabanValidatorAutoFix": "true",
    "azkabanUserName": "abain"
}
```
The value for the azkabanZipTask key should be the name of a Gradle Zip task. Typically, you will want to set this to be the name of a Hadoop zip task generated configuration the Hadoop zip extension.