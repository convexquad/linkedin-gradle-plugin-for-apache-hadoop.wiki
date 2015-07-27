#### Table of Contents
* [Hadoop DSL Features](#hadoop-dsl-features)
  * [Building the DSL for Azkaban](#building-the-dsl-for-azkaban)
  * [DSL Language Reference](#dsl-language-reference)

#### Hadoop DSL Features
The Hadoop Plugin comes with the Hadoop DSL, which makes it easy to specify workflows and jobs for Hadoop workflow schedulers.

**(Since version 0.3.9)** If for some reason you need to disable the Hadoop DSL Plugin, you can pass `-PdisableHadoopDslPlugin` on the Gradle command line or add `disableHadoopDslPlugin=true` to your `gradle.properties` file.

##### Building the DSL for Azkaban
Right now, Azkaban is the only Hadoop workflow scheduler which can be targeted by the Hadoop DSL, but eventually the Hadoop Plugin may include compilers for other schedulers such as Apache Oozie.

To see how to use the Hadoop DSL to build job files for Azkaban, see [Azkaban Features](./Azkaban-Features).

##### DSL Language Reference
The Hadoop DSL Language Reference is documented on its own page: [Hadoop DSL Language Reference](./Hadoop-DSL-Language-Reference).