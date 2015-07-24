#### Source Control Management Features

**(Since version 0.3.9)** The Hadoop Plugin comes with features to record source control metadata about your artifacts and to build a source code zip for your project.

It is useful to include this information with the zip file that you upload to Hadoop workflow schedulers like Azkaban. If something goes wrong with your workflow, you (or other developers, or the operations team) can download your zip file and examine the metadata and original source code to help determine the problem.

If for some reason you need to disable the SCM Plugin, you can pass `-PdisableScmPlugin` on the Gradle command line or add `disableScmPlugin=true` to your `gradle.properties` file.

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

##### Excluding Binary Resources from the Sources Zip
**(Since version 0.5.1. Contributed by Anant Nag.)** By default, the buildSourceZip task excludes a few default directories from the zip, including your project's build directories. Users with large binary resources stored in their project folders will find that these resources are added to the sources zip. If the binary resources are very large, this may make the cause the build to be much slower.

The build sources task supports an exclusion list. To add things to the exclusion list, do the following:
Run the `gradle writeScmPluginJson` task to generate a default `.scmPlugin.json` file in your top-level project's root directory. You only need to run this task once. Add this file to your source control.

Edit this file and add entries to the "sourceExclude" entry in this JSON file. The entries can be Ant-style wildcard patterns like those under https://docs.gradle.org/1.7/userguide/working_with_files.html#sec:File_trees.
If you wish to disable the sources zip altogether, you can disable the ScmPlugin, although this is highly discouraged.