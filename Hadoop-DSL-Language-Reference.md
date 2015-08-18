#### Table of Contents
* [Hadoop DSL Language Reference](#hadoop-dsl-language-reference)
  * [What the Hadoop DSL is Not](#what-the-hadoop-dsl-is-not)
  * [Version Updates](#version-updates)
  * [Building the Hadoop DSL](#building-the-hadoop-dsl)
  * [Hadoop DSL GroovyDoc Jars](#hadoop-dsl-groovydoc-jars)
  * [Hadoop DSL Source Jars](#hadoop-dsl-source-jars)
  * [Learning the Hadoop DSL By Example](#learning-the-hadoop-dsl-by-example)
    * [Declarative Workflows, Jobs and Their Dependencies](#declarative-workflows-jobs-and-their-dependencies)
    * [Building the DSL](#building-the-dsl)
    * [Gradle and Groovy Integration](#gradle-and-groovy-integration)
    * [Gradle and Groovy Problems](#gradle-and-groovy-problems)
    * [Variables, Names and Scope](#variables-names-and-scope)
    * [Definition Sets](#definition-sets)
    * [Workflow Functions](#workflow-functions)
    * [Workflow Functions - Child Workflows](#workflow-functions---child-workflows)
    * [Namespaces](#namespaces)
    * [Hadoop Closures](#hadoop-closures)
    * [Property Files](#property-files)
    * [Property Sets](#property-sets)
  * [Job Functions](#job-functions)
    * [Job](#job)
    * [CommandJob](#commandjob)
    * [HadoopJavaProcessJob](#hadoopjavaprocessjob)
    * [HadoopJavaJob](#hadoopjavajob)
    * [HiveJob](#hivejob)
    * [JavaJob](#javajob)
    * [JavaProcessJob](#javaprocessjob)
    * [NoOpJob](#noopjob)
    * [PigJob and PigLiJob](#pigjob-and-piglijob)
    * [VoldemortBuildPushJob](#voldemortbuildpushjob)
    * [KafkaPushJob](#kafkapushjob)
    * [Complete PigLiJob Example for Users at LinkedIn](#complete-piglijob-example-for-users-at-linkedin)
  * [Expert Hadoop DSL Functionality by Example](#expert-hadoop-dsl-functionality-by-example)
    * [Cloning Jobs, Workflows and Namespaces](#cloning-jobs-workflows-and-namespaces)
    * [Clearing Job Dependencies and Workflow Targets While Cloning](#clearing-job-dependencies-and-workflow-targets-while-cloning)
    * [Using Fully Qualified Names](#using-fully-qualified-names)
    * [Scope Control Functions](#scope-control-functions)
    * [lookup](#lookup)
    * [global](#global)
    * [Programming with Classes and Objects](#programming-with-classes-and-objects)
  * [Hadoop DSL Language Reference FAQ](#hadoop-dsl-language-reference-faq)

#### Hadoop DSL Language Reference
This is the language reference for the **LinkedIn Gradle DSL for Apache Hadoop**. For the sake of brevity, we shall refer to the DSL as simply the "Hadoop DSL".

The Hadoop DSL is a language for specifying jobs and workflows for Hadoop workflow schedulers like Azkaban and Apache Oozie. The Hadoop DSL makes it easy to express your Hadoop workflows in a consistent fashion. With the Hadoop DSL:

* You can easily describe your jobs in a single file (or several files), instead of having to create one Azkaban job file per job
* The Hadoop DSL is an embedded Groovy DSL, so it is (basically) just Groovy. You can use Groovy code anywhere you want throughout the DSL.
* While you will mostly use the DSL to specify your workflows and jobs, you can also drop down and manually work with the classes and objects that define the DSL.
* The DSL is statically compiled into job files at build time. Since it's statically compiled, it can be statically checked! The static checker will catch all kinds of potential problems with your jobs at build time. This will end the edit-upload-run-repeat cycle of having to edit your job files until you finally get them all specified correctly.

While the DSL should be convenient for all Hadoop users, the true win from the DSL is for large Hadoop workflows, i.e. workflows with dozens or even hundreds of jobs. In projects like these, users actually need code to generate and control their workflows. This is exactly what the Hadoop DSL provides.

The DSL lets users think about their Hadoop workflows as being "programmable" (which includes statically checking them), rather than simply thinking about their workflows as a loose collection of property files.

##### What the Hadoop DSL is Not
The Hadoop DSL is not a DSL for writing Hadoop jobs. Plenty of tools and frameworks for this already exist, like Apache Pig, Apache Hive, Java Map-Reduce, etc.

##### Version Updates
The following versions of the Hadoop Plugin contain feature updates to the Hadoop DSL:

| Version | Description |
|---------|-------------|
| **0.5.17** | **Hadoop Plugin zip extension and `azkabanUpload` task work correctly with `hadoopClosure`. Last recommended version in the 0.5.x series.** |
| 0.5.15 | The `nameNode` property on `KafkaPushJob` is not required again. |
| 0.5.8 | Support for `hadoopClosure` |
| 0.5.3	| Support for `definitionSet`. The `nameNode` property on `KafkaPushJob` types is now required. |
| 0.5.2 | Support for `namespace` |
| **0.4.7** | **Last stable version before 0.5.x features** |
| 0.4.5	| You can use objects as values with `set <properties, jvmProperties, confProperties>`. They will be converted to strings at build time. Added `usesDisableAuditing` method for the `KafkaPushJob` job type. |
| 0.4.2	| Ability to clear workflow targets and job dependencies; read-before-write static check is now a warning instead of an error |
| 0.4.1	| Support for child workflows |
| 0.3.6	| Support for `propertySet` for property sets and `set confProperties` for Hadoop configuration properties |
| 0.2.9	| Initial stable release |

##### Building the Hadoop DSL
To compile the Hadoop DSL into Azkaban job and property files, see [Azkaban Features](https://github.com/convexquad/hadoop-plugin/wiki/Azkaban-Features).

Right now, Azkaban is the only Hadoop workflow scheduler which can be targeted by the Hadoop DSL, but eventually the Hadoop Plugin may include compilers for other schedulers such as Apache Oozie.

##### Hadoop DSL GroovyDoc Jars
The Hadoop Plugin builds a complete set of GroovyDoc jars for the Hadoop DSL classes (and for most of the classes in the Hadoop Plugin) as project artifacts.

At LinkedIn, you can find the latest GroovyDoc jar by going to `go/artifactory` and running the search `hadoop-plugin-*-groovydoc.jar`. Download the latest GroovyDoc jar into a directory and explode the docs by running `jar xvf hadoop-plugin-VERSION-groovydoc.jar`.

##### Hadoop DSL Source Jars
If need be, you can check the Hadoop DSL source code if you need to know exactly how something works. The Hadoop Plugin builds a complete set of source jars as project artifacts.

At LinkedIn, the source jars are published in Artifactory in the same way as GroovyDoc jars; just search for `hadoop-plugin-*-sources.jar` instead. Of course, you can also just look through the code in GitHub.

##### Learning the Hadoop DSL By Example
###### Declarative Workflows, Jobs and Their Dependencies
The basic idea of the Hadoop DSL is to write down your Hadoop workflows, jobs and their dependencies.
```
hadoop {
  // Write down where you want the job files to be generated!
  buildPath "conf/jobs"
 
  // Write down your workflows!
  workflow('workflow1') {
    hiveJob('job1') {   // job1 has no other jobs on which it depends
      usesQuery 'show tables;'
    }
 
    pigLiJob('job2') {
      uses 'src/main/pig/pigScript.pig'
      depends 'job1'    // job2 depends on job1
    }
     
    targets 'job2'      // workflow1 executes job2, which depends on job1, etc.
  }
 
  // Write down another workflow!
  workflow('workflow2') {
    // More jobs here
  }
}
```

###### Building the DSL
When the task that compiles the DSL into Azkaban job files runs, it doesn't just build all the jobs you have declared. The build process does the following:
* Finds the workflows added to the `hadoop` block
* Examines the jobs on which the workflows depend
* Transitively walks the graph of job dependencies, and builds all the jobs it encounters

No other jobs in the DSL get built. The reason for this is so that you can declare jobs and workflows in the global scope (outside of a `hadoop` block) and then easily manipulate them later - just like global variables!

We'll see an example of how this is useful once we discuss cloning jobs and workflows. If you are just getting started, you probably want to add all your workflows within a `hadoop` block (and all your jobs within those workflows), so that all the workflows you declare get built.
``` 
// NOT built - not in a workflow!
pigLiJob('job1') {
}
 
// NOT built - not in a hadoop block!
workflow('workflow1') {
  pigLiJob('job1') {
  }
  targets 'job1'
}
 
// NOT built - not in a hadoop block!
propertyFile('propertyFile1') {
  set properties: [
    'foo' : 'bar'
  ]
}
 
hadoop {
  // Specify where to generate the job files
  buildPath "conf/jobs"
 
  workflow('workflow1') {
    pigLiJob('job1') { // NOT built - nothing transitively depends on it!
    } 
    pigLiJob('job2') { // Built
    }
    pigLiJob('job3') {
      depends 'job2'   // Causes job2 to be built
    }
    hiveJob('job4') {
      depends 'job2'   // Causes job2 to be built
    }
    targets 'job3', 'job4'  // workflow1 targets job3 and job4, this causes job3 and job4 to be built
  }
 
  // NOT built - not in a workflow!
  pigLiJob('job1') {
  }
 
  workflow('workflow2') {
    // More jobs here
  }
}
 
// You can have more than one hadoop block if you like, perhaps it makes your DSL code easier to read.
// You don't need to re-specify the buildPath if you already specified it from another hadoop block.
hadoop {
  workflow('workflow3) {
    // More jobs here
  }
}
```

###### Gradle and Groovy Integration
The DSL is just fancy Groovy + Gradle. Since it's an embedded DSL, you can use Groovy anywhere, or access Gradle functionality by writing code in-line in the DSL.
```
// It's just Groovy! You can write down Groovy directly in the DSL.
def myVariable1 = true
def myVariable2 = true
 
def myFunction() {
  // do something
}
 
def pigSrcDir = 'src/main/pig'
def countByCountryJob3 = 'count_by_country3.job'
 
workflow('workflow1') {
  if (myVariable1) {     // No, REALLY it's just Groovy. You can write down code blocks, import classes,
    pigLiJob('job1') {   // define and call functions, etc. in the DSL.
      uses 'src/main/pig/count_by_country1.job'    // Groovy can use single-quoted strings, but note the gotcha below!
    }
  }
  else {
    pigLiJob('job2') {
      if (myVariable2) {
        uses "${pigSrcDir}/count_by_country2.job"  // Groovy GOTCHA: to do ${dollar sign replacement}, you MUST use a double-quoted string.
      }
      else {
        uses "${pigSrcDir}/count_by_country3.job"
      }
    }
  }
 
  // Since it's Groovy, you can do things like add jobs in a loop, and declare that the workflow targets all of them.
  for (int i = 0; i < 3; i++) {
    pigLiJob("myPigJob${i}") {
      uses "${pigSrcDir}/pigScript${i}.pig"
    }
    targets "myPigJob${i}"  // The workflow targets method is additive, so the workflow will depend on all the jobs in the loop
  }
  
  myFunction()  // Invoke the Groovy function we defined earlier
}

// REALLY, REALLY it's just Groovy. The variable workflow2 is now a Workflow object (that contains a Pig job) that you can
// manipulate programmatically. We'll get into this later.
def workflow2 = workflow('workflow2') { pigLiJob('job3') { } }
```

If you were paying close attention, you might have wondered how the DSL keywords like `workflow` or `pigJob` are implemented. These are just Groovy methods exposed by the Hadoop Plugin that set properties that can be later used by the Plugin during its build phase. Remember, it's just Groovy!

###### Gradle and Groovy Problems
Gradle and Groovy each have a few painful idiosyncrasies that are guaranteed to cause you problems if you don't know about them.

* Groovy `def` variables are limited to the scope of the Gradle file in which you declare them.
* Dollar-sign variable replacement requires the use of double-quotes as in `"${myVariable}"` and does not work with Groovy single quotes.
```
def myVariable1 = "src/main/pig"
def myVariable2 = '${myVariable1}'  // Is the string "${myVariable1}"
def myVariable3 = "${myVariable1}"  // Is the string "src/main/pig"
```

###### Variables, Names and Scope
You might have noticed that whenever we have created workflows or jobs in the DSL, that we have named them with a string - for example, `pigJob('job2')`. As a programming language, the most interesting thing about the Hadoop DSL is that it has explicit (static) scope, but dynamic name resolution at build time.

This feature lets you declare objects in a convenient way and have the names be resolved by the DSL at build time. This is more easily understood with an example. In a normal programming language (with static scope), you might have:
``` 
int x = 1;
int y = x + z; // ERROR: z not defined
int z = 2;
```
However, in the Hadoop DSL, the names will be resolved at build time for you:
```
workflow('workflow1') {
  targets 'job1'                  // job1 is not defined yet, but that's ok
  job('job1') { depends 'job2' }  // Now job1 is defined - job2 is not defined yet, but that's ok
  job('job2') { }                 // Now both job1 and job2 are defined - at build time, everything will resolve correctly
}
```
The DSL has proper scoping, similar to a programming language. In addition to the local name, each object named in the DSL has an explicit fully-qualified name. For most users, you won't need to use the fully-qualified name, but advanced users may find this helpful.
```
workflow('workflow1') { }  // The name workflow1 is now bound in global scope with the fully-qualified name workflow1
hiveJob('job1') { }        // The name job1 is now bound in global scope with the fully-qualified name job1
workflow('workflow1') { }  // Error! You can't redefine workflow1 in global scope!
hiveJob('job1') { }        // Error! You can't redefine job1 in global scope!
 
hadoop {
  workflow('workflow1') {  // The name workflow1 is now bound in hadoop scope with the fully-qualified name .hadoop.workflow1. The name workflow1 now hides the previously-declared workflow1 within the global scope.
    pigLiJob('job1') {     // The name job1 is now bound in .hadoop.workflow1 scope with the fully-qualified name .hadoop.workflow1.job1. The name job1 now hides the previously-declared job1 within the global scope.
    }
    targets 'job1'         // This job1 will resolve at build time to .hadoop.workflow1.job1
  }
 
  workflow('workflow1') {  // Error! You can't redefine workflow1 in hadoop scope!
  }
 
  workflow('workflow2') {
    addJob('job1') {       // This job1 will resolve to job1 in global scope. This method adds a clone of job1 to workflow2 and binds it in workflow2 scope.
    }
    targets 'job1'         // This job1 then resolves to the job1 we just added to workflow2 scope.
  }
}
```

###### Definition Sets
**(Since version 0.5.3)** To get around the problem that Groovy `def` variables are limited to the scope of the Gradle file in which they are declared, the Hadoop DSL declarative definition sets. You can think of a definition set as a named set of Groovy `def` variables.

The values of variable in a definition set can be retrieved with the `lookupDef` method. You can use `lookupDef` purely to lookup values that you think of as Hadoop DSL property values, or you can use it directly with Groovy logic that affects how you construct Hadoop DSL elements. When you use `lookupDef` to get the value of a definition, it will first look for the definition in the current definition set. If it is not found, it will then check the default definition set (called "default").

You can change the current definition set with the `setDefinitionSet` method and retrieve the current definition set name by using the `definitionSetName` method. This allows you to have Groovy logic that is customized for each definition set. To reset the current definition set to the default definition set, call `setDefinitionSet` with the name "default".

Since definition sets are meta-level constructs (you can use them to affect your Groovy logic), they are not technically named Hadoop DSL elements. Thus, definition sets are not added to Hadoop DSL scopes, and you cannot use them with the regular lookup function. Definition sets always exist in their plugin-wide scope, regardless of where they are declared.
```
// Add definitions to the default definition set (called "default")
definitionSet defs: [
  var1: "val1",
  var2: "val2"
]
 
// Create a new named definition set
definitionSet name: "context1", defs: [
  var2: 'VAL2'
  var3: 3
]
 
// If you redeclare an existing definition set, the existing one is updated. This allows you to extend
// definition sets across more than one file.
definitionSet name: "context1", defs: [
  var4: true
]
 
// Now you can use the lookupDef method to lookup the values in any Gradle file
assert(lookupDef("var1") == "val1")  // From the default definition set
 
setDefinitionSet "context1"          // Set the current definition set to be context1
assert(lookupDef("var1") == "val1")  // var1 is not in the definition set context1, but is in the default set
assert(lookupDef("var2") == "VAL2")  // var2 is found in the definition set context1
assert(lookupDef("var3") == 3)       // var3 is found in the definition set context1
 
setDefinitionSet "default"           // Reset the current definition set to be the default set
assert(lookupDef("var2") == "val2")  // This time we find var2 in the default definition set
 
// One use case of lookupDef is to set configurable property values
job('job1') {
  set properties: [
    'property1': lookupDef('var1')
  ]
}
 
// Another is to use lookupDef to affect your actual Groovy logic
setDefinitionSet 'context1'
 
if (lookupDef('var4') == true) {
  // Do something
} else {
  // Do something else
}
 
// You can use the definitionSetName method to get the name of the current definition set. Often, you
// will want to encapsulate definitionSet-specific logic within its own namespace to avoid name clashes.
namespace(definitionSetName()) {
  if (definitionSetName() == "cluster1") {
    // cluster1-specific logic
  }
  else if (definitionSetName() == "default") {
    // etc.
  }
}
```

###### Workflow Functions
As you have seen, workflows in the Hadoop DSL are collections of jobs and property files. The workflow declares job targets, and the jobs have dependencies between them that determine the topological order in which the jobs in the workflow will execute.
```
workflow('workflowName') {
  // Declare your jobs
  // Then declare the target jobs on which your workflow depends. The build process will transitively walk these dependencies when it builds the jobs.
  targets 'job1', 'job2'
}

// You can also declare workflows inside of workflows! See the section below on inner workflows.
```

###### Workflow Functions - Child Workflows
**(Since version 0.4.1)** You can declare workflows inside of workflows and declare dependencies between the parent and child workflows. This may allow you to express your overall workflows in a more natural and readable fashion.

Another way this can be useful is to declare a workflow once in global scope, then use the clone function to add it as a child workflow to many other workflows, overriding some of the properties of the new child workflow each time. For more information about this, see the section on cloning here.

For Azkaban, the Hadoop DSL will build job files for child workflows in subfolders of the folder in which the parent flow is built. We made the design decision that the child workflows do not actually produce Azkaban "embedded" flow types. Rather, when you examine the parent workflow in Azkaban, the entire flow (including the child workflows) will appear in Azkaban as one seamless flow (although you will see obvious places in the flow where the child workflows begin and end).
``` 
workflow('parentFlow') {
  job('job1') { ... }
 
  // Declare a child workflow
  workflow('childFlow1') {
    flowDepends 'job1'        // Use the flowDepends method to declare dependencies on jobs (and other child workflows) in the parent workflow
    job('job2') {
      ...
    }
    targets 'job2'
  }
 
  job('job2') {
    depends 'childFlow1'      // Jobs can now depend on child workflows
  }
 
  workflow('childFlow2') {
    flowDepends 'childFlow1'  // Child workflows can depend on other child workflows (in the parent workflow)
     
    // You can declare workflows inside of workflows inside of workflows, etc.
    workflow('grandChildFlow1') {
      ...
    }
 
    targets 'grandChildFlow1'
  }
 
  targets 'job2', 'childFlow2' // The overall parent workflow can depend on its child workflows
}
```

###### Namespaces
**(Since version 0.5.1)** To prevent name clashes within a scope, you can nest Hadoop DSL elements within a namespace. You can then clone a namespace (including all of its child elements) to a new namespace, and then customize elements within the new namespace using the `lookup` function.
```
hadoop {
  buildPath "conf/jobs"
 
  namespace('namespace1') {
    workflow('workflow1') { // Bound in the namespace1 scope with fully qualified name .hadoop.namespace1.workflow1
      pigJob('pigJob1') {   // Fully qualified name of the job is .hadoop.namepsace1.workflow1.pigJob1
        uses 'src/main/pig/pigScript1.pig'
      }
      targets 'pigJob1'
    }
  }
 
  // For convenience, if you declare the same namespace more than once, it will continue
  // the previous namespace
  namespace('namespace1') {
    workflow('workflow2') {
      pigJob('pigJob2') {
        uses 'src/main/pig/pigScript2.pig'
      }
      targets 'pigJob2'
    }
  }
 
  // Clone the entire namespace1 into namespace2 and customize the jobs there
  addNamespace('namespace1', 'namespace2') {
    lookup('workflow2') {
      lookup('pigJob2') {
        uses 'src/main/pig/PIGSCRIPT2.pig'
      }
    }
  }
}
```

###### Hadoop Closures
**(Since version 0.5.8)** Hadoop closures are a feature that makes it easy to re-evaluate Hadoop DSL code against different definition sets. Together with `namespace` and `definitionSet`, `hadoopClosure` is intended to make it possible for you to build Hadoop DSL workflows customized for different Hadoop clusters (although this is not the only use-case).

The basic idea is that since closures are first-class constructs in Groovy, you can save a reference to a closure and evaluate it as many times as you wish. In general, you usually would like to evaluate your `hadoopClosure` blocks for each `definitionSet` that you have defined.

To make sure the results of applying the closure more than once don't cause name clashes, you generally want to encapsulate the contents of a `hadoopClosure` within a `namespace`.

You could implement this idea with regular Groovy closures, but `hadoopClosure` automates some of the steps for you. To use `hadoopClosure`, do the following:
* Declare your definition sets with `definitionSet`
* Use a `hadoopClosure` block to declare the Hadoop DSL code you would like re-evaluated for each `definitionSet`
* Within the `hadoopClosure` block, declare a `namespace` (using the current definition set name, which you can get with the `definitionSetName` method) so that each time the closure is re-evaluated, generated Hadoop DSL elements will have unique fully-qualified names
* At the bottom, invoke the `evalHadoopClosures` method to evaluate your Hadoop closures against the definition sets you declared (or the default definition set)

Another reason for using a `namespace` within a `hadoopClosure` is that compiled Hadoop DSL code within the `namespace` is written to its own subdirectory. When you build zip artifacts for each grid (perhaps by configuring the [Hadoop zip extension](./Source-Control-Management-Features#configuring-the-hadoop-zip-extension)), this makes it easy to use a Gradle `CopySpec` that picks out the correct subdirectory for that particular grid.
```
// Example of using Hadoop closures for multi-grid builds. First, declare definition sets for each grid.
definitionSet name: 'nertz', defs: [
  var1 : 'val1_nertz',
  var2 : true
]
definitionSet name: 'war', defs: [
  var1 : 'val1_war',
  var2 : false
]
 
// Now declare hadoopClosure blocks for each set of Hadoop DSL code blocks you want re-evaluated per grid.
// The hadoopClosure block is just like a regular hadoop block except that its evaluation is deferred.
hadoopClosure closure: {
  // You should usually encapsulate Hadoop DSL code in a hadoopClosure within
  // within a namespace so that the fully-qualified element names will be unique.
  namespace(definitionSetName()) {  // Returns the current definition set name!
    workflow('workflow1') {
      pigJob('pigJob1') {
        uses 'src/main/pig/pigScript.pig'
      }
      // Another use case is to customize runtime logic per definition set
      if (lookupDef('var2')) {
        noOpJob('noOpJob1') {
          depends 'pigJob1'
        }
        targets 'noOpJob1'
      }
      else {
        targets 'pigJob1'
      }
    }
  }
}
 
// You can have multiple hadoopClosure blocks. Remember that you can have them in any order, since the evaluation is deferred.
hadoopClosure closure: {
  namespace(definitionSetName()) {
    workflow('workflow2') {
      noOpJob('noOpJob1') {
        set properties: [
          'foo' : 'bar'
        ]
      }
      targets 'noOpJob1'
    }
  }
}
 
// Then have a regular hadoop block. You can have regular Hadoop DSL code in it like normal, except
// that it is evaluated immediately (like normal) instead of the deferred evaluation you get with
// hadoopClosure blocks. You might want to leave some of your code in a regular hadoop block; it's
// up to you!
hadoop {
  buildPath "jobs"
  cleanPath false
 
  // You can evaluate your Hadoop closures against the default definition set, if you don't have named sets
  // evalHadoopClosures()  // You need to add the parentheses, so that Groovy will find the right overload

  // More often, you will evaluate your Hadoop closures against your named definition sets
  evalHadoopClosures 'nertz'
  evalHadoopClosures 'war'
}
```

###### Property Files
You can easily build property files. Like anything else, you have to add them to a `hadoop` block for them to actually get built.
```
hadoop {
  buildPath "conf/jobs"
 
  // This will build the file common.properties containing myPropertyA=valA and myPropertyB=valB
  propertyFile('common') {
    set properties: [
      'myPropertyA' : 'valA',
      'myPropertyB' : 'valB'
    ]
  }
}
```

###### Property Sets
**(Since version 0.3.7)** Property sets are an easy way to declare sets of properties. The nice thing about property sets is that they can inherit from other property sets; then jobs and property files can inherit from a property set. This makes it really easy to build different groups of properties and then apply them in different workflows, jobs and property files.

Property sets are in-memory abstractions only; to actually write properties to disk, declare a `propertyFile` or job that inherits from your property set and build that instead.
```
propertySet('common') {
  set properties: [
    'myPropertyA' : 'valA',
    'myPropertyB' : 'valB'
  ]
}
 
propertySet('javaCommon') {
  baseProperties 'common'          // Inherit from common
  set jvmProperties: [
    'jvmPropertyName1' : 'jvmPropertyValue1'
  ]
  set properties: [
    'myPropertyB' : 'valBUpdated'  // Override an inherited property
  ]
}
 
propertySet('hadoopCommon') {
  baseProperties 'javaCommon'      // Inherit from javaCommon, which inherits from common
  set jvmProperties: [
    'jvmPropertyName2' : 'jvmPropertyValue1Updated'
    'jvmPropertyName2' : 'jvmPropertyValue2'
  ]
  set confProperties: [
    'mapred.foo.bar' : 'foobar'
  ]
}
 
hadoop {
  buildPath "conf/jobs"
  
  // This will build the file global.properties containing all the properties of the propertySet 'common'
  propertyFile('global') {
    baseProperties 'common'
    set properties: [
      'myPropertyA' : 'valAUpdated'         // Override an inherited property
    ]
  }
 
  workflow('workflow1') {
    hadoopJavaJob('job1') {
      baseProperties 'hadoopCommon'         // job1 now inherits all properties from the propertySet 'hadoopCommon'
      set confProperties: [
        'mapred.foo.bar' : 'foobarUpdated'  // Override this inherited property
      }
    }
    targets 'job1'
  }
}
```

##### Job Functions
You can easily declare different types of jobs using the Hadoop DSL. When the Hadoop DSL is built, it will compile the jobs into Azkaban job files. Here is a complete reference for the different types of jobs you can declare and how they are compiled into job files.

###### Job
The `Job` class is intended as a base class - you will probably never declare a pure `job` in your DSL. However, all job types inherit the methods and properties of the `Job` class.
```
// Job is the base class for all other job types. You will probably never declare a pure Job
// in your DSL, but all job types support the following syntax and properties.
job('jobName') {
  reads files: [
    'foo' : '/data/databases/foo',      // Declares that this job reads this HDFS path. Will be used during static checking of the DSL.
    'bar' : '/data/databases/bar',
  ]
  writes files: [
    'bazz' : '/user/bazz/foobar'        // Declares that this job writes this HDFS path. Will be used during static checking of the DSL.
  ]
  set properties: [
    'propertyName1' : 'propertyValue1'  // Sets propertyName1=propertyValue1 in the job file
  ]
  depends 'job1'                        // Sets dependencies=job1 in the job file
}

// About reads and writes: these are optional, but highly recommended methods you can use to declare the HDFS paths your job reads and
// writes. If you use these, the static checker will verify that if you have a workflow with job A that writes a certain path and job
// B that reads it, that job B is (directly or transitively) dependent on job A, or it will issue a warning. This is a common (and
// hard to diagnose) race condition that can be prevented by this static check.
```

###### CommandJob
Extends the `Job` class. Intended as cron-like functionality to run non-Hadoop scripts or Unix commands.
```
def commands = ['echo "hello"', 'echo "This is how one runs a command job"', 'whoami']

commandJob('jobName') {      // Sets type=command in the job file
  uses 'echo "hello world"'  // Exactly one of uses or usesCommands is required
  usesCommands commands      // Exactly one of uses or usesCommands is required
  // All other Job syntax is supported
}
```

###### HadoopJavaProcessJob
**(Since version 0.3.6)** Extends the `JavaProcessJob` class. This is an abstract base class for all Hadoop-related jobs implemented in Java. All concrete subclasses of this class have access to the declarative syntax below.
```
concreteHadoopJavaProcessJob('jobName') {     // This class is abstract. HadoopJavaJob, JavaJob, HiveJob, and PigJob are all concrete subclasses of HadoopJavaProcessJob.
  caches files: [
    'foo.jar' : '/user/bazz/foo.jar'          // Adds /user/abain/foo.jar#foo.jar to mapred.cache.files and sets mapred.create.symlink to yes
  ]
  cachesArchive files: [
    'foobar' : '/user/bazz/foobar.zip'        // Adds /user/abain/foobar.zip#foobar to mapred.cache.archives and sets mapred.create.symlink to yes
  ]
  set confProperties: [
    'mapred.property1' : 'value1',            // Sets hadoop-inject.mapred.property1=value1 in the job file
    'mapred.property2' : 'value2'             // Sets hadoop-inject.mapred.property2=value2 in the job file 
  ]
  queue 'marathon'                            // Sets mapred.job.queue.name=marathon in the job file
  // All other JavaProcessJob syntax is supported
}
```

###### HadoopJavaJob
Extends the `HadoopJavaProcessJob` class. This is the main job type you should use for Java Map-Reduce jobs.
```
hadoopJavaJob('jobName') {                    // Sets type=hadoopJava in the job file
  uses 'com.linkedin.foo.HelloHadoopJavaJob'  // Required. Sets job.class=com.linkedin.foo.HelloHadoopJavaJob in the job file
  // All other HadoopJavaProcessJob syntax is supported
}
```

###### HiveJob
**(Set parameters method since version 0.3.6)** Extends the `HadoopJavaProcessJob` class. The job type for Apache Hive scripts.
```
hiveJob('jobName') {           // Sets type=hive in the job file
  uses "hello.q"               // Sets hive.script=hello.q in the job file
  set parameters: [
    'param1' : 'val1',         // Sets hivevar.param1=val1 in the job file
    'param2' : 'val2'          // Sets hivevar.param2=val2 in the job file
  ]
  // All other HadoopJavaProcessJob syntax is supported
}
```

###### JavaJob
Extends the `HadoopJavaProcessJob` class. Don't use `javaJob` as it has been deprecated. Use `hadoopJavaJob` if your job needs to access HDFS, or `javaProcessJob` if your job consists of plain Java code (i.e. it's not a Hadoop job).
```
javaJob('jobName') {                    // Sets type=java in the job file
  uses 'com.linkedin.foo.HelloJavaJob'  // Required. Sets job.class=com.linkedin.foo.HelloJavaJob in the job file
  // All other HadoopJavaProcessJob syntax is supported
}
```

###### JavaProcessJob
**(jvmClasspath, set jvmProperties, Xms and Xmx methods since version 0.3.6)** Extends the `Job` class. The job type for Java jobs that do not require secure access to HDFS. This job type adds the ability to set JVM parameters and to set the memory properties of the JVM that runs the process.

Please note that the JVM-related syntax for this job type affect the JVM for the process started by Azkaban that runs the job only. In particular, this functionality DOES NOT set JVM properties for the map and reduce tasks of Hadoop jobs.
```
javaProcessJob('jobName') {                    // Sets type=javaprocess in the job file
  uses 'com.linkedin.foo.HelloJavaProcessJob'  // Required. Sets java.class=com.linkedin.foo.HelloJavaProcessJob in the job file
  jvmClasspath './*:./lib/*'                   // Sets the classpath of the JVM started by Azkaban to run the job
  set jvmProperties: [                         // Sets jvm.args=-DpropertyName1=propertyValue1 -DpropertyName2=propertyValue2 in the job file.
    'jvmPropertyName1' : 'jvmPropertyValue1',  // These arguments are passed to the JVM started by Azkaban to run the job.
    'jvmPropertyName2' : 'jvmPropertyValue2'
  ]
  Xms 96                                       // Sets -Xms for the JVM started by Azkaban to run the job
  Xmx 384                                      // Sets -Xmx for the JVM started by Azkaban to run the job
  // All other Job syntax is supported
}
```

###### NoOpJob
Extends the `Job` class. Using `noOpJob` allows you to create dependencies on multiple sub-jobs.
```
noOpJob('jobName') {           // Sets type=noop in the job file
  depends 'job1', 'job2'       // Typically in a NoOpJob the only thing you will ever declare are job dependencies
}
```

###### PigJob and PigLiJob
Extends the `HadoopJavaProcessJob` class. The job type for Apache Pig scripts. 

The `li-hadoop-plugin` jar additionally defines the `PigLiJob` type for users at LinkedIn. Within LinkedIn, you should use this type as Azkaban will set your grid jar dependencies correctly when it sees the `pigLi` job type. You should not use this job type outside of LinkedIn.
```
pigLiJob('jobName') {          // Sets type=pigLi in the job file
  uses 'myScript.pig'          // Required. Sets pig.script=myScript.pig in the job file
  reads files: [
    'foo' : '/data/databases/foo' // Declares that this job reads this HDFS path and sets the Pig parameter param.foo=/data/databases/foo in the job file
  ]
  writes files: [
    'bazz' : '/user/bazz/foobar'  // Declares that this job writes this HDFS path and sets the Pig parameter param.bazz=/user/bazz/foobar in the job file
  ]
  set parameters: [
    'param1' : 'val1',         // Sets the Pig parameter param.param1=val1 in the job file
    'param2' : 'val2'          // Sets the Pig parameter param.param2=val2 in the job file
  ]
  // All other HadoopJavaProcessJob syntax is supported
}
```

### VoldemortBuildPushJob
Extends the `HadoopJavaJob` class. The job type for Voldemort build-and-push jobs.
```
voldemortBuildPushJob('jobName') {
  usesStoreName 'test-store'          // Required
  usesClusterName 'tcp://foo:10103'   // Required
  usesInputPath '/user/foo/input'     // Required
  usesOutputPath '/user/foo/output'   // Required
  usesStoreOwners 'foo@linkedin.com'  // Required
  usesStoreDesc 'Store for testing'   // Required
  usesTempDir '/tmp/foo'              // Optional
  usesRepFactor 2                     // Optional
  usesCompressValue false             // Optional
  usesKeySelection 'memberId'         // Optional
  usesValueSelection 'lastName'       // Optional
  usesNumChunks(-1)                   // Optional
  usesChunkSize 1073741824            // Optional
  usesKeepOutput false                // Optional
  usesPushHttpTimeoutSeconds 86400    // Optional
  usesPushNode 0                      // Optional
  usesBuildStore true                 // Optional
  usesPushStore true                  // Optional
  usesFetcherProtocol 'hftp'          // Optional
  usesFetcherPort '50070'             // Optional
  usesAvroSerializerVersioned false   // Optional
  usesAvroData false                  // Optional
  usesAvroKeyField 'memberId'         // Optional unless isAvroData is true
  usesAvroValueField 'firstName'      // Optional unless isAvroData is true
  // All other HadoopJavaJob syntax is supported
}
```

###### KafkaPushJob
Extends the `HadoopJavaJob` class. The job type for Kafka build-and-push jobs.

This job type is not included with open-source Azkaban, but the jar for this job type is open-source at https://github.com/apache/kafka/tree/trunk/contrib/hadoop-producer. However, you may have to do some configuration within Azkaban to support using it.

```
kafkaPushJob('jobName') {
  usesInputPath '/data/databases/MEMBER2/MEMBER_PROFILE/#LATEST'  // Required
  usesTopic 'kafkatestpush'                                       // Required
  usesNameNode 'hdfs://eat1-magicnn01.grid.linkedin.com:9000'     // Optional (Required in versions 0.5.3 through 0.5.14)
  usesBatchNumBytes 1000000                                       // Optional
  usesDisableSchemaRegistration true                              // Optional
  usesKafkaUrl 'eat1-ei2-kafka-vip-c.stg.linkedin.com:10251'      // Optional
  usesSchemaRegistryUrl 'http://eat1-app501:10252/schemaRegistry/schemas'  // Optional
  usesDisableAuditing true                                        // (Since version 0.4.5) Optional
  // All other HadoopJavaJob syntax is supported
}
```

###### Complete PigLiJob Example for Users at LinkedIn
Here is a complete example of a workflow declaring a Pig jobs from the Hadoop Starter Kit multiproduct (example Hadoop code internal to LinkedIn).
```
apply plugin: 'li-hadoop'

def memberSummary = '/data/derived/member/summary#LATEST'
def memberAccount = '/data/databases/MEMBER2/MEMBER_ACCOUNT/#LATEST'

hadoop {
  buildPath "conf/jobs"

  workflow('countFlow') {
    pigLiJob('countByCountry') {                // Sets type=pigLi in the job file
      uses 'src/main/pig/count_by_country.pig'  // Sets pig.script=src/main/pig/count_by_country.pig in the job file
      reads files: [
        'member_summary': memberSummary         // Declares that this job reads this HDFS path and sets the Pig parameter param.member_summary=/data/derived/member/summary#LATEST in the job file
      ]
      writes files: [
        // Declares that this job writes this HDFS path and sets the Pig parameter param.output_path=hadoop-starter-kit/hello-pig-azkaban/count_by_country in the job file
        'output_path': 'hadoop-starter-kit/hello-pig-azkaban/count_by_country'
      ]
      set properties: [
        'pig.additional.jars': "hello-pig-udf-${project.version}.jar"  // Sets pig.additional.jars=hello-pig-udf-x.y.z.jar in the job file
      ]
    }

    pigLiJob('memberEventCount') {
      uses 'src/main/pig/member_event_count.pig'
      reads files: [
        'event_path': '/data/tracking/EndorsementsEndorseEvent'
      ]
      writes files: [
        // Declares that this job writes this HDFS path and sets the Pig parameter param.output_path=hadoop-starter-kit/hello-pig-azkaban/member_event_count in the job file
        'output_path': 'hadoop-starter-kit/hello-pig-azkaban/member_event_count'
      ]
      set parameters: [
        'num_days': 2  // Sets the Pig parameter param.num_days=2 in the job file
      ]
    }

    targets 'countByCountry', 'memberEventCount'
  }
}
```

##### Expert Hadoop DSL Functionality by Example
###### Cloning Jobs, Workflows and Namespaces
One of the most powerful features of the Hadoop DSL is the ability to define jobs and workflows (often in global scope) and then clone them into additional places using the `addJob` and `addWorkflow` functions.

When you clone objects, the DSL gives you a very convenient syntax to override things from the original object with new values. This is an incredibly useful way to define workflows and jobs once in global scope and then quickly build multiple (slightly different) versions of them by cloning them into a `hadoop` block.

**(Since version 0.5.3)** You can additionally clone entire namespaces with the `addNamespace` function. This will clone everything under the namespace.
```
// Example of cloning jobs

// Declare job1 in global scope
job('job1') {
  set properties: [
    'foo': '1'
  ]
}

hadoop { 
  workflow('workflow1') {
    addJob('job1', 'job0') {   // Directly clone job1 from global scope into workflow1 and rename it job0
      set properties: [        // When cloning a job, you can use job syntax inside the brackets to easily override anything from the original job
        'foo': '2',
        'bar': '1'
      ]
    }
    addJob('job1') {           // Directly clone job1 from global scope into workflow1
      depends 'job0'           // Make job1 depend on the job0 you previously cloned into workflow1
    }
    targets 'job1'
  }
}
```
You can clone workflows similarly using the `addWorkflow` function. One very helpful pattern is to declare a workflow in global scope, and then clone it as a child workflow into many other workflows. This can help you eliminate a lot of redundant DSL code.
```
// Example of cloning workflows

// Declare commonWorkflow in global scope
workflow('commonWorkflow') {
  job('job1') {
    ...
  }
  targets 'job1'
}

hadoop {
  // Directly clone commonWorkflow from global scope into hadoop scope and give it the new name workflow1
  addWorkflow('commonWorkflow', 'workflow1') {
  }

  workflow('workflow2') {
    job('job1') { ... }

    // Directly clone commonWorkflow from global scope as a child workflow of workflow2
    addWorkflow('commonWorkflow') {
      flowDepends 'job1'
    }

    job('job2') {
      depends 'commonWorkflow'
    }

    targets 'job2'
  }
}
```

###### Clearing Job Dependencies and Workflow Targets While Cloning
**(Since version 0.4.2)** When cloning jobs or workflows, you might want to clear previously declared job dependencies or workflow targets. The DSL supports an easy syntactic way to do so.
```
// Example of clearing job dependencies and workflow targets

workflow('workflow1') {
  job('job1') { ... }
  job('job2') { ... }
  job('job3') { depends 'job1' }
  job('job4') { ... }
  targets 'job4'
}

addWorkflow('workflow1', 'workflow2') {
  lookup('job3') {
    depends clear: 'true', targetNames: ['job2']  // Clears the previously declared dependency of job3 on job1
  }
  targets clear: 'true', targetNames: ['job3']    // Clears the previously declared workflow target job4
}
```

###### Using Fully Qualified Names
Using fully qualified names, you can directly clone jobs and child workflows from one workflow to another. This might be easier than declaring a version of the object in global scope and cloning it onto both workflows. A fully qualified name is a name that starts with a "." character and that has the form `.outerScopeName.innerScopeName1.innerScopeNameN.objectName`.
```
// Declare job1 in global scope
job('job1') {
  set properties: [
    'foo': '1'
  ]
}

hadoop { 
  workflow('workflow1') {
    job('job1') {  // This job1 now "hides" the name job1 from global scope. If you refer to job1 inside workflow1 scope, you will get this job1.
    }
    addJob('.job1', 'job2') {  // Directly clone job1 from global scope into workflow1. To get the job1 from global scope, use its fully qualified name ".job1".
      set properties: [        // When cloning a job, you can use job syntax inside the brackets to easily override anything from the original job
        'foo': '2',
        'bar': '1'
      ]
    }
  }
 
  addWorkflow('.hadoop.workflow1', 'workflow2') {  // You could have just said 'workflow1' here, since they are in the same scope, but just for an example I'm using workflow1's fully qualified name
    // See the section below on the lookup function on how to customize the workflow when you clone it using the addWorkflow function
  }
}
 
// You could also clone things the other way, i.e. from within hadoop scope to global scope
addJob('.hadoop.workflow2.job1', 'job2') {  // Remember that workflow2 has a job1, because workflow2 was cloned from workflow1, which had a job1
}
```

###### Scope Control Functions
The DSL exposes two additional functions that can help advanced users fine-tune their jobs and workflows: `lookup` and `global`. In particular, the `lookup` function can help you customize objects that you are cloning.

###### lookup
The `lookup` function is an extremely helpful function that looks up (returns) a named object. When you use the `lookup` function, you can use DSL syntax to easily alter the returned object. This can be extremely powerful when used together with cloning.
```
pigLiJob('pigLiJob') {
  uses 'src/main/foo.pig'
}
 
// Once you lookup an object, you can use that object's native DSL syntax to alter it, i.e. the
// same syntax used in the cloning section.
lookup('pigLiJob) {
  uses 'src/main/bar.pig'
}
 
// This is particularly helpful when cloning jobs, workflows and namespaces! Here's an example.
workflow('workflow1') {
  pigLiJob('job1') {
    uses 'src/main/foo.pig'
    set parameter: [
      'bazz' : 'barbazz'
    ]
  }
}
 
namespace('namespace1') {
  workflow('wf1') {
    job('j1') {
      set properties: [
        'foo' : 'bar'
      ]
    }
  }
}
 
hadoop {
  addWorkflow('workflow1') {   // Clone workflow1 into hadoop scope
    lookup('job1') {           // Now lookup job1 in the cloned workflow and syntactically update its values!
      uses 'src/main/bar.pig'
      set parameter: [
        'bazz' : 'barbazz1'
      ]
    }
  }
 
  // When cloning namespaces, you'll often need a series of nested lookups to get
  // down to the right object you want to update.
  addNamespace('namespace1') { // Clone namespace1 into hadoop scope
    lookup('wf1') {
      lookup('j1') {
        set properties: [
          'foo' : 'BAR'
        ]
      }
    }
  }
  // OR you could have done a fully-qualified lookup instead:
  // lookup('.hadoop.namespace1.wf1.job1').setJobProperty('foo', 'BAR')
}
```
You can also use `lookup` as an easy entry point for programming with the actual underlying classes and objects in the DSL, since lookup simply returns the underlying object. See the section below on Programming with Classes and Objects for more information.
```
pigLiJob('pigLiJob') {
  uses 'src/main/foo.pig'
}

// Lookup the PigLiJob object and set its API script property directly instead of with DSL syntax
lookup('pigLiJob').uses 'src/main/bar.pig'
 
// Another way you could do this is to set the object to a def and then manipulate that
def myJob = lookup('pigLiJob')
myJob.uses 'src/main/bazz.pig'
```

###### global
**(Deprecated since version 0.5.3 - Use Hadoop DSL `definitionSet` instead)** The `global` method allows you to bind objects into global scope. In particular, any object with a "name" property can be bound into global scope.

It is intended for use when you need to create Hadoop DSL objects directly with the Groovy API. This can be useful as objects you create manually with the API are not automatically bound to any DSL scope - this enables you to add them to the global scope.

The following example is the envisioned use case for `global`. The use of `global` can be dangerous if you use it with an object that is already bound in some scope, as it will additionally be bound to the global scope. This can cause unpredictable behavior with the DSL. If you want to use `global`, please let us know, as we currently consider it to be experimental.
```
// Manually create a PigJob with the API
def job = new com.linkedin.gradle.hadoopdsl.PigJob("job1")
 
// This would fail as manually created jobs are not bound in the DSL explicit scope
// lookup('job1').script = "src/main/pig/count_by_country1.pig"
 
// Bind the job in global scope to its name 'job1'
global job
 
// Now the job is bound with the name 'job1' and can be used with all the syntactic DSL methods: lookup, addJob, etc.
lookup('job1').script = "src/main/pig/count_by_country1.pig"
```
An additional use of the `global` method is to allow you to pass Groovy objects in between Gradle files. Normally, the scope of a Groovy `def` is limited to the Gradle file in which it is declared; however, using `global` you can pass objects between your Gradle scripts, which can be very helpful if you have a large project.

###### Programming with Classes and Objects
The DSL is defined by classes and objects, just like anything else in Groovy. It's possible to ignore the DSL syntax and write your workflows and jobs using the API with straight Groovy code.

Additionally, you can save a reference to your object as a Groovy `def` or use `lookup` to get a reference to the objects you have declared, and then manipulate them with the API.

The best way to understand the API is to read the GroovyDoc. See the section on GroovyDoc for more information.
```
// Example is with version 0.3.6

// Manually create a PigJob with the API
def job1 = new com.linkedin.gradle.hadoopdsl.job.PigJob("job1")
job1.uses("src/main/pig/count_by_country.pig")
job1.setParameter("member_summary", "/data/derived/member/summary#LATEST")
job1.setParameter("output", "count_by_country.dat")

// Manually create a Properties object with the API
def propertyFile1 = new com.linkedin.gradle.hadoopdsl.Properties("properties1")
propertyFile1.setJvmProperty("jvmProperty1", "jvm1")
propertyFile1.setJobProperty("myPropertyA", "valA")
propertyFile1.setJobProperty("myPropertyB", "valB")

// Manually create a Workflow with the API and add the job and properties object to it
def workflow1 = new com.linkedin.gradle.hadoopdsl.Workflow('classes1Workflow1', project)
workflow1.jobs.add(job1)
workflow1.properties.add(propertyFile1)
workflow1.targets 'job1'

// Add the workflow to the HadoopDslExtension so it will be built
hadoop.buildPath "jobs"
hadoop.cleanPath false
hadoop.workflows.add(workflow1)
```

##### Hadoop DSL Language Reference FAQ
[Hadoop DSL Language Reference FAQ](./Hadoop-DSL-Language-FAQ)