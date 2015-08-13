#### Table of Contents
* [Source Control Management Features](#source-control-management-features)
  * [Scm Features at LinkedIn](#scm-features-at-linkedin)
  * [Scm Tasks](#scm-tasks)
    * [gradle printScmMetadata](#gradle-printscmmetadata)
    * [gradle buildScmMetadata](#gradle-buildscmmetadata)
    * [gradle buildSourceZip](#gradle-buildsourcezip)
    * [gradle writeScmPluginJson](#gradle-writescmpluginjson)
    * [gradle buildHadoopZips](#gradle-buildhadoopzips)
  * [Excluding Binary Resources from the Sources Zip](#excluding-binary-resources-from-the-sources-zip)
  * [Configuring Hadoop Zip Archives with the Hadoop Zip Extension](#configuring-hadoop-zip-archives-with-the-hadoop-zip-extension)
    * [hadoopRuntime Gradle Configuration](#hadoopruntime-gradle-configuration)
    * [Hadoop Zip Extension libPath Method](#hadoop-zip-extension-libpath-method)
    * [Hadoop Zip Extension base Method](#hadoop-zip-extension-base-method)
    * [Hadoop Zip Extension main Method](#hadoop-zip-extension-main-method)
    * [Hadoop Zip Extension cluster Method](#hadoop-zip-extension-cluster-method)
    * [Hadoop Zip Extension zip Method](#hadoop-zip-extension-zip-method)
    * [Configuring the Hadoop Zip Extension](#configuring-the-hadoop-zip-extension)

#### Source Control Management Features
**(Since version 0.3.9)** The Hadoop Plugin comes with features to record source control metadata about your artifacts, to build a source code archive for your project and to build Hadoop zip artifacts.

It is useful to include the source code archive with the zip file that you upload to Hadoop workflow schedulers like Azkaban. If something goes wrong with your workflow, you (or other developers, or the operations team) can download your zip file and examine the metadata and original source code to help determine the problem.

If for some reason you need to disable the ScmPlugin, you can pass `-PdisableScmPlugin` on the Gradle command line or add `disableScmPlugin=true` to your `gradle.properties` file.

##### Scm Features at LinkedIn
At LinkedIn, you don't need to run any of these tasks. They will automatically be run when you build an Azkaban zip artifact. The build metadata file and the sources zip will be added to the Azkaban zip automatically.

##### Scm Tasks
###### gradle printScmMetadata
This task prints information about your project's source control management system to standard output.

###### gradle buildScmMetadata
This task writes information about your project's source control management system to the `buildMetadata.json` file in your project's build directory.

###### gradle buildSourceZip
This task builds a sources zip, starting from the root Gradle project and excluding all project build directories. This zip will be written to the build directory of the root project under the distributions folder.

###### gradle writeScmPluginJson
This task writes out a default `.scmPlugin.json` file into your top-level project's root directory that contains the ScmPlugin's default configuration information.

###### gradle buildHadoopZips
This task builds the Hadoop zip archives you have configured in the Hadoop zip extension in your `build.gradle` file. See the section below on how to configure the Hadoop zip extension.

##### Excluding Binary Resources from the Sources Zip
**(Since version 0.5.1 - Contributed by Anant Nag from the LinkedIn Hadoop Dev India Team)** By default, the `buildSourceZip` task excludes a few default directories from the zip, such as your project's build directories.

However, users with large binary resources stored in their project folders will find that these resources are added to the sources zip. If the binary resources are large, this may cause the build process to be much slower.

The `buildSourceZip` task supports an exclusion list. To add things to the exclusion list, do the following:
Run the `gradle writeScmPluginJson` task to generate a default `.scmPlugin.json` file in your top-level project's root directory. You only need to run this task once. Add this file to your source control.

Edit this file and add entries to the "sourceExclude" entry in this JSON file. The entries can be Ant-style wildcard patterns like those under https://docs.gradle.org/1.7/userguide/working_with_files.html#sec:File_trees.

If you wish to disable the sources zip altogether, you can disable the ScmPlugin, although this is highly discouraged.

##### Configuring Hadoop Zip Archives with the Hadoop Zip Extension
**(Since version 0.5.14 - Contributed by Anant Nag from the LinkedIn Hadoop Dev India Team)** Typically in a Hadoop project you want to build zip archives as your main project artifacts and upload them to Azkaban or Oozie.

Using the Hadoop Plugin, you can declaratively specify what zips to generate in your `build.gradle` file by configuring the Hadoop zip extension. Usually, you just want to declare a single zip file, but sometimes you might want to declare zip files for different Hadoop clusters and customize what files go into each zip.

###### hadoopRuntime Gradle Configuration

Applying the Hadoop Plugin will create the `hadoopRuntime` Gradle dependency configuration. If your project also applies the `java` plugin, the `hadoopRuntime` configuration will automatically extend the `runtime` configuration and the `jar` task.

By default, everything in the `hadoopRuntime` configuration will be added to the root directory of the zip, but you can change this by setting the `libPath` property when you configure the Hadoop zip extension.

###### Hadoop Zip Extension `libPath` Method
When you configure the `hadoopZip` extension, invoking the `libPath` method sets the directory inside the Hadoop zip archives that will contain the contents of the `hadoopRuntime` configuration. By default, this is set to the root directory of the zip.

###### Hadoop Zip Extension `base` Method
Invoking the `base` method with a Gradle `CopySpec` causes the `CopySpec` to be added to every zip archive configured in the extension. The idea behind this method is to provide an easy way to specify files that should be added to every zip.

###### Hadoop Zip Extension `main` Method
Invoking the `main` method results in the creation of a zip whose name is `projectName-projectVersion.zip` with no classifier. The idea behind this method is to provide a way to declare your zip when you only want to produce a single zip artifact.

###### Hadoop Zip Extension `cluster` Method
**(Removed in version 0.5.15 - Use the `zip` method instead)** Invoking the `cluster` method results in the creation of a zip whose name is `projectName-projectVersion-clusterName.zip` with `clusterName` as the classifier. The idea behind this method is to provide a way to produce different zip artifacts for different Hadoop clusters.

###### Hadoop Zip Extension `zip` Method
**(Since version 0.5.15)** Invoking the `zip` method results in the creation of a zip whose name is projectName-projectVersion-zipName.zip with zipName as the classifier. The idea behind this method is to provide a way to produce different zip artifacts for different Hadoop clusters or workflow managers. Using this method is optional.

###### Configuring the Hadoop Zip Extension
Here is an example:
```
// In your build.gradle file
apply plugin: "hadoop"
 
// Declare a hadoopRuntime dependency that will be added to the Hadoop zip archives
hadoopRuntime "log4j:log4j:1.2.16"

// Declare that your build depends on the Hadoop zips, and that the Hadoop zips depend on building the Hadoop DSL
startHadoopZips.dependsOn buildAzkabanFlows
build.dependsOn buildHadoopZips
 
// Now configure the Hadoop zip extension
hadoopZip {
  // The directory in the zip file in which the contents of the hadoopRuntime configuration will be placed
  libPath = "lib"
 
  // Invoke the "base" method to specify CopySpecs that should be added to every zip
  base {
    from("src/main/pig") {
      into "src/main/pig"
    }
  }
 
  // Invoke the "main" method to generate a zip with no classifier
  main {
    // Includes CopySpecs from "base" (if specified)
    // from ... into ...
  }
 
  // Invoke the "zip" method to generate other zip files (with a classifier)
  zip("azkabanNertz") {
    // Includes CopySpecs from "base" (if specified)
    from("azkaban") {
      into "."
    }
    // You can add extra brackets to get lazy evaluation of a folder whose contents may change, such as the folder that gets populated when the Hadoop DSL builds
    from { fileTree("azkaban/nertz").files } {
      into "."
    }
  }
 
  // You can use "zip" more than once to generate several zip files
  zip("azkabanWar") {
    // Includes CopySpecs from "base" (if specified)
    from("azkaban") {
      into "."
    }
    // You can add extra brackets to get lazy evaluation of a folder whose contents may change, such as the folder that gets populated when the Hadoop DSL builds
    from { fileTree("azkaban/war").files } {
      into "."
    }
  }
}
```