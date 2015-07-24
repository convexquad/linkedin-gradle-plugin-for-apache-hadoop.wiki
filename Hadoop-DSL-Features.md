#### Hadoop DSL Features

The Hadoop Plugin comes with the Hadoop DSL, which makes it easy to specify workflows and jobs for Hadoop workflow schedulers.

Right now, Azkaban is the only Hadoop workflow scheduler which can be targeted by the Hadoop DSL, but eventually the Hadoop Plugin may include compilers for other schedulers such as Apache Oozie.

To see how to use the Hadoop DSL to build job files for Azkaban, see [Azkaban Features](https://github.com/convexquad/hadoop-plugin/wiki/Azkaban-Features).

**(Since version 0.3.9)** If for some reason you need to disable the Hadoop DSL Plugin, you can pass `-PdisableHadoopDslPlugin` on the Gradle command line or add `disableHadoopDslPlugin=true` to your `gradle.properties` file.

##### DSL Language Reference
The Hadoop DSL Language Reference is documented on its own page: [Hadoop DSL Language Reference](https://github.com/convexquad/hadoop-plugin/wiki/Hadoop-DSL-Language-Reference).