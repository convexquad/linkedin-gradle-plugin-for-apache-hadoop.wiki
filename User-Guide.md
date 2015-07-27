###### Table of Contents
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

##### Using the Open-Source Plugin

Once you have built the Plugin jar, add it to the `buildscript` section of your `build.gradle`. Then to use the plugin, add the following to your `build.gradle`:

```
// In your build.gradle file:
buildscript {
  dependencies {
    classpath files("<path>/hadoop-plugin-<version>.jar"); // replacing <path> and <version> as appropriate
  }
}

apply plugin: 'hadoop'
```

##### Using the Plugin at LinkedIn
The Hadoop Plugin is distributed as a part of `RUM`. However, in your `product-spec.json` you need to tell `RUM` to apply the plugin to your multiproduct. To do this, simply add the following to the "product" section of your `product-spec.json`:
```
// In your product-spec.json:
"product": {
  ...
  "li-hadoop-plugin": {
    "version": "<version-number>"
  }
}
```
To get updates to the Hadoop Plugin, just change the version number. To get a known good version number, get the Hadoop Starter Kit by running `mint checkout hadoop-starter-kit` and check the `li-hadoop-plugin` version number in its `product-spec.json`.

Then to use the plugin, add the following to your `build.gradle`:
```
// For a working example, refer to the Hadoop Starter Kit multiproduct (go/HadoopStarterKit)
// In the file <multiproduct>/<project>/build.gradle:
apply plugin: 'li-hadoop'
```

##### Plugin Tasks

To see all of the Hadoop Plugin tasks, type `gradle tasks` in any project in which you added `apply plugin: 'hadoop'` and look at the section titled `Hadoop Plugin tasks`. For example, you might see:

```
Hadoop Plugin tasks
-------------------
buildAzkabanFlows - Builds the Hadoop DSL for Azkaban. Have your build task depend on this task.
buildPigCache - Build the cache directory to run Pig scripts by Gradle tasks
run_count_by_country.pig - Run the Pig script src/main/pig/count_by_country.pig
run_count_by_country_python.pig - Run the Pig script src/main/pig/count_by_country_python.pig
run_member_event_count.pig - Run the Pig script src/main/pig/member_event_count.pig
run_postal_code.pig - Run the Pig script src/main/pig/postal_code.pig
run_verify_recommendations.pig - Run the Pig script src/main/pig/verify_recommendations.pig
runPigJob - Runs a Pig job configured in the Hadoop DSL with gradle runPigJob -Pjob=<job name>. Uses the Pig parameters and JVM properties from the DSL.
showPigJobs - Lists Pig jobs configured in the Hadoop DSL that can be run with the runPigJob task
```

Some of these tasks will help you run and debug Pig scripts, and some of these tasks are related to the Hadoop DSL. See the sections below for descriptions of each.

#### Apache Pig Features

[Apache Pig Features](./Apache-Pig-Features)

#### Azkaban Features

[Azkaban Features](./Azkaban-Features)

#### Hadoop DSL Features

[Hadoop DSL Features](./Hadoop-DSL-Features)

#### Source Control Management Features

[Source Control Management Features](./Source-Control-Management-Features)