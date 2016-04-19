#### Table of Contents
* [Overview](#overview)
  * [Using the Open-Source Plugin](#using-the-open-source-plugin)
  * [Using the Plugin at LinkedIn](#using-the-plugin-at-linkedin)
  * [Plugin Tasks](#plugin-tasks)
* [Apache Pig Features](#apache-pig-features)
* [Azkaban Features](#azkaban-features)
* [Hadoop DSL Features](#hadoop-dsl-features)
* [Source Control Management Features](#source-control-management-features)

#### Overview
This is the **LinkedIn Gradle Plugin for Apache Hadoop** User Guide. For the sake of brevity, we will refer to the plugin as simply the "Hadoop Plugin".

The Hadoop Plugin will help you more effectively build, test and deploy Hadoop applications. In particular, the Plugin will help you easily work with Hadoop applications like Apache Pig and build workflows for Hadoop workflow schedulers like Azkaban and Apache Oozie.

The Plugin includes the **LinkedIn Gradle DSL for Apache Hadoop** (which we shall refer to as simply the "Hadoop DSL"), a language for specifying jobs and workflows for Hadoop workflow schedulers like Azkaban and Apache Oozie. Go directly to the [Hadoop DSL Language Reference](./Hadoop-DSL-Language-Reference).

##### Using the Open-Source Hadoop Plugin

The Hadoop Plugin is now published on [plugins.gradle.org](https://plugins.gradle.org/plugin/com.linkedin.gradle.hadoop.HadoopPlugin). Click on the link for a short snippet to add to your `build.gradle` file to start using the Hadoop Plugin today!

##### Using the Hadoop Plugin at LinkedIn

If you are using the Hadoop Plugin internally at LinkedIn, see our comprehensive instructions at go/HadoopPlugin on the LinkedIn Wiki to start using the Plugin.

##### Hadoop Plugin Tasks

To see all of the Hadoop Plugin tasks, run `gradle tasks` in the project directory of your Hadoop Plugin project and look at the section titled `Hadoop Plugin tasks`. You may see something like:

```
Hadoop Plugin tasks
-------------------
azkabanNertzHadoopZip - Creates a Hadoop zip archive for azkabanNertz
azkabanUpload - Uploads Hadoop zip archive to Azkaban
azkabanWarHadoopZip - Creates a Hadoop zip archive for azkabanWar
buildAzkabanFlows - Builds the Hadoop DSL for Azkaban. Have your build task depend on this task.
buildHadoopZips - Builds all of the Hadoop zip archives. Tasks that depend on Hadoop zips should depend on this task
buildOozieFlows - Builds the Hadoop DSL for Apache Oozie. Have your build task depend on this task.
buildPigCache - Build the cache directory to run Pig scripts by Gradle tasks. This task will be run automatically for you.
buildScmMetadata - Writes SCM metadata about the project to the project's build directory
checkDependencies - Task to help in controlling and monitoring the dependencies used in the project
CRTHadoopZip - Creates a Hadoop CRT deployment zip archive
disallowLocalDependencies - Task to disallow users from checking in local dependencies
oozieCommand - Runs the oozieCommand specified by -Pcommand=CommandName
oozieUpload - Uploads the Oozie project folder to HDFS
printScmMetadata - Prints SCM metadata about the project to the screen
run_count_by_country.pig - Run the Pig script src/main/pig/count_by_country.pig with no Pig parameters or JVM properties
run_count_by_country_python.pig - Run the Pig script src/main/pig/count_by_country_python.pig with no Pig parameters or JVM properties
run_member_event_count.pig - Run the Pig script src/main/pig/member_event_count.pig with no Pig parameters or JVM properties
run_postal_code.pig - Run the Pig script src/main/pig/postal_code.pig with no Pig parameters or JVM properties
run_verify_recommendations.pig - Run the Pig script src/main/pig/verify_recommendations.pig with no Pig parameters or JVM properties
runPigJob - Runs a Pig job configured in the Hadoop DSL with gradle runPigJob -Pjob=<job name>. Uses the Pig parameters and JVM properties from the DSL.
runSparkJob - Runs a Spark job configured in the Hadoop DSL with gradle runSparkJob -PjobName=<job name> -PzipTaskName=<zip task name>. Uses the Spark parameters and JVM properties from the DSL.
showPigJobs - Lists Pig jobs configured in the Hadoop DSL that can be run with the runPigJob task
showSparkJobs - Lists Spark jobs configured in the Hadoop DSL that can be run with the runSparkJob task
startHadoopZips - Container task on which all the Hadoop zip tasks depend
writeAzkabanPluginJson - Writes a default .azkabanPlugin.json file in the project directory
writeOoziePluginJson - Writes a default .ooziePlugin.json file in the project directory
writeScmPluginJson - Writes a default .scmPlugin.json file in the root project directory
```

Some of these tasks will help you run and debug Hadoop jobs, some of them are related to the Hadoop DSL, and some of them will help you upload to Azkaban. See the sections below for descriptions of each.

#### Hadoop DSL Language

The Hadoop Plugin comes with the Hadoop DSL, which makes it easy to specify workflows and jobs for Hadoop workflow schedulers.

**(Since version 0.3.9)** If for some reason you need to disable the Hadoop DSL Plugin, you can pass `-PdisableHadoopDslPlugin` on the Gradle command line or add `disableHadoopDslPlugin=true` to your `gradle.properties` file.

##### Hadoop DSL Language Reference
The Hadoop DSL Language Reference is documented on its own page at [Hadoop DSL Language Reference](./Hadoop-DSL-Language-Reference).

##### Building the Hadoop DSL for Azkaban
Right now, Azkaban is the only Hadoop workflow scheduler which can be targeted by the Hadoop DSL, but eventually the Hadoop Plugin may include compilers for other schedulers such as Apache Oozie.

To see how to use the Hadoop DSL to build job files for Azkaban, see [Azkaban Features](./Azkaban-Features).

#### Hadoop Runtime Dependency Configuration
Applying the Hadoop Plugin will create the `hadoopRuntime` dependency configuration. You should add dependencies to this configuration that your Hadoop code doesn't need at compile time, but needs at runtime when it executes on the grid.

For projects that also apply the Java Plugin, the `hadoopRuntime` configuration automatically extends the `runtime` configuration and adds the `jar` task. By default, everything in the `hadoopRuntime` configuration will be added to each Hadoop zip artifact you declare in the `hadoopZip` block.
```
// In your <rootProject>/<project>/build.gradle:
// Declare Hadoop runtime dependencies using the hadoopRuntime dependency configuration
dependencies {
  hadoopRuntime "org.apache.avro:avro:1.7.7"
  // ...
}
```

#### Hadoop Zip Artifacts
**(Since version 0.5.14 - Contributed by Anant Nag from the Hadoop Dev India Team)** The Hadoop Plugin includes a number of features for building Hadoop zip artifacts that can be uploaded to your Hadoop workflow scheduler. These features are declarative in nature - you declare the exact contents of your zip files and how they are laid out.

These features were specifically designed this way to reduce the amount of "magic" that happens while building your Hadoop zips. Our previous generations of Hadoop developer tools at LinkedIn did a lot of magic when built zips, and as a consequence users had a very difficult time understanding errors related to launching their Hadoop jobs.

##### Declare the Library Path and Hadoop Zip Artifacts
To configure what zip artifacts you want to build, declare a `hadoopZip` block. Each zip you build will contain all of the dependencies in the `hadoopRuntime` dependency configuration. By default, these dependencies will be placed in the root directory of the zip. However, you can customize this path within the zip by setting the `libPath` property in the `hadoopZip` block. Most users either set this property to `./lib` or just leave it set to the default value.

Within a `hadoopZip` block, invoke the `zip` method to declare a Hadoop zip artifact. Invoking the `zip` method creates a Gradle Zip tasks whose artifact name is set to `projectName-projectVersion-zipName.zip` (with `zipName` as the artifact classifier). With this method, you can declare zip artifacts for different Hadoop clusters or workflow managers. You can customize the contents of each zip by using Gradle [CopySpecs](https://docs.gradle.org/current/javadoc/org/gradle/api/file/CopySpec.html).
```
// In your <rootProject>/<project>/build.gradle:
// Declare that your build depends on the Hadoop zips, and that Hadoop zips depend on building the Hadoop DSL
startHadoopZips.dependsOn buildAzkabanFlows
build.dependsOn buildHadoopZips
 
hadoopZip {
  // Declare the directory in the zip file to which the contents of the hadoopRuntime configuration will be added.
  // By default, this is set to the root directory of the zip, but users often set it to "lib".
  libPath = "lib"
 
  // Declare Hadoop zip artifacts by using "zip". The idea is to give you an easy to way generate zips that are customized
  // for different Hadoop clusters or workflow managers. The zip name is added as a classifier to the artifact name.
  zip("azkaban") {
    // Add extra brackets for lazy evaluation of the Hadoop DSL buildPath folder
    from { fileTree("azkaban").files } {
      into "."
    }
  }
 
  // You can use zip more than once to specify many zips for different clusters or workflow managers
  zip("oozie") {
    // Add extra brackets for lazy evaluation of the Hadoop DSL buildPath folder
    from { fileTree("oozie").files } {
      into "."
    }
  }
}
```

##### Declare Base CopySpecs
Within a `hadoopZip` block, you can declare a base block with Gradle CopySpecs that should be added to every Hadoop zip you declare (including the `main` zip, if you declare one). The idea behind this method is to provide an easy way to specify common files that should be added to every zip. Using this declaration is optional.

Using `base` is an especially convenient way to add the files that are the same for every cluster to your Hadoop zip artifacts. In the following example, we show how to add the compiled Hadoop DSL files that are common to all clusters using `base`, and then declare Hadoop `zip` artifacts that additionally contain cluster-specific Hadoop DSL files.
```
hadoop {
  buildPath "azkaban"
  
  // Declare a Hadoop DSL namespace to hold grid-specific elements
  namespace("grids") {
    // Usually you will evaluate Hadoop closures against cluster-specific definition sets, but for this
    // example we'll just hardcode in some property files
    namespace("nertz") {
      propertyFile("gridProperties") {
        // set properties ...
      }
    }
    namespace("war") {
      propertyFile("gridProperties") {
        // set properties ...
      }
    }
  }
  
  // Declare Hadoop DSL elements common to all grids
  // ...
}
  
hadoopZip {
  // Declare base CopySpecs that will be included in all the other Hadoop zips you declare
  base {
    from("src/main/pig") {
      into "src/main/pig"
    }
    // Add all the compiled Hadoop DSL files except for the grid-specific files under azkaban/grids
    from { fileTree("azkaban").exclude("grids").files } {  // Add extra brackets for lazy evaluation of the Hadoop DSL buildPath folder
      into "."
    }
  }
  
  // Automatically includes the base CopySpecs. Also add the grid-specific Hadoop DSL files for the "Nertz" grid.
  zip("azkabanNertz") {
    from { fileTree("azkaban/grids/nertz").files } {       // Add extra brackets for lazy evaluation of the Hadoop DSL buildPath folder
      into "."
    }
  }
  
  // Automatically includes the base CopySpecs. Also add the grid-specific Hadoop DSL files for the "War" grid.
  zip("azkabanWar") {
    from { fileTree("azkaban/grids/war").files } {         // Add extra brackets for lazy evaluation of the Hadoop DSL buildPath folder
      into "."
    }
  }
}
```

##### Declare the Main Zip Artifact
Within a `hadoopZip` block, invoking the `main` method results in the creation of a zip whose name is `projectName-projectVersion.zip` with no classifier. The idea behind this method is to provide a way to declare your zip when you know you only want to produce a single zip artifact. Using this method is optional.

At LinkedIn, you probably DO NOT want to declare a `main` zip. You usually want to use the LinkedIn-specific `CRT` method to declare a zip artifact that is setup correctly for CRT. This method is intended for open source users.

##### Hadoop Zip Artifact Tasks

###### Generated `<zipName>HadoopZip` Tasks

For each zip artifact you declare in the `hadoopZip` block using the `zip` method, a Gradle Zip task will be generated called `<zipName>HadoopZip`. If you run `gradle tasks` and look in the `Hadoop Plugin tasks` section, you should see all of the generated Zip tasks there.
```
// Declaring the "azkaban" zip in the hadoopZip block will generate the Zip task named azkabanHadoopZip
hadoopZip {
  zip("azkaban") {
    // ...
  }
}
```

###### `startHadoopZips` and `buildHadoopZips` Tasks

These are no-op placeholder tasks that allow you to setup task dependencies related to building the Hadoop zip artifacts you declared in the `hadoopZip` block.

When the Hadoop zip artifacts are built, first the `startHadoopZips` task runs, then the generated Zip tasks for each zip you declared in the `hadoopZip` block run, and finally the `buildHadoopZips` task runs. If you declare that `startHadoopZips` depends on task A, you are guaranteed that task A will run before any Hadoop zip artifacts are built. Similarly, if you declare that task B depends on `buildHadoopZips`, you are guaranteed that the Hadoop zips will have finished building before task B starts.

Usually, you want to declare that the task that builds the Hadoop DSL depends on the `startHadoopZips` task, and that the `build` task depends on the `buildHadoopZips` task. See the section on Azkaban features for more information and examples: [Azkaban Features](./Azkaban-Features).

#### Azkaban Features

[Azkaban Features](./Azkaban-Features)

#### Apache Pig Features

[Apache Pig Features](./Apache-Pig-Features)

#### Apache Spark Features

[Apache Spark Features](./Apache-Spark-Features)

#### Dependency Management Features

Here

#### Source Code Metadata Features

[Source Code Metadata Features](./Source-Code-Metadata-Features)

