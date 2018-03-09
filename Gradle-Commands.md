### Gradle Command Line
// generate profile report
$ gradle --profile <tasks>


### build.gradle

test.maxParallelForks = 4

// to disable the report generation.performance improvement
test {
    reports.html.enabled = false
    reports.junitXml.enabled = false
}
//Compiler daemon
// allows you to run the compiler as a separate process by using the following configuration for any JavaCompile task:
<taskname>.options.fork = true
tasks.withType(JavaCompile) {
    options.fork = true
}
//Incremental compilation
tasks.withType(JavaCompile) {
    options.incremental = true
}

### gradle.properties
org.gradle.jvmargs=-Xmx2048M