### build.gradle

test.maxParallelForks = 4

// to disable the report generation.performance improvement
test {
    reports.html.enabled = false
    reports.junitXml.enabled = false
}


### gradle.properties
org.gradle.jvmargs=-Xmx2048M