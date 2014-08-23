I have been playing with [Apache Jackrabbit](http://jackrabbit.apache.org) today, while doing some research for one of my personal projects, and while it seems to have matured a bit since the last time I looked into it, the documentation has stagnated. Granted, it still works as a jump-start better than nothing at all, but it really does not reflect the current state of the API. I present here a more modern take on the "[First Hops](http://jackrabbit.apache.org/first-hops.html)" document based on what I did for my research - I am using Gradle, Groovy, and generally more modern versions of the libraries involved. Maybe this can help others, or myself at a later date.

## Getting Started

The quickest and easiest way to get started is using an embedded `TransientRepository`. Create a project directory and create a `build.groovy` Gradle build file similar to the following:

```groovy
apply plugin: 'groovy'

repositories {
    jcenter()
}

dependencies {
    compile 'org.codehaus.groovy:groovy-all:2.3.6'

    compile 'javax.jcr:jcr:2.0'
    compile 'org.apache.jackrabbit:jackrabbit-core:2.8.0'
    compile 'org.slf4j:slf4j-log4j12:1.7.7'
}
```

This will give you the required dependencies and a nice playground project to work with.

## Logging in to Jackrabbit

In the `src/main/groovy` directory of the project, create a file called `Rabbits.groovy` with the following code:

```groovy
import groovy.util.logging.Slf4j
import org.apache.jackrabbit.core.TransientRepository

import javax.jcr.Repository
import javax.jcr.Session

@Slf4j
class Rabbits {

    static void main(args) throws Exception {
        Repository repository = new TransientRepository(
            new File('./build/repository')
        )

        Session session = repository.login()
        try {
            String user = session.getUserID()
            String name = repository.getDescriptor(Repository.REP_NAME_DESC)

            log.info 'Logged in as {} to a {} repository.', user, name

        } finally {
            session.logout()
        }
    }
}
```

Also, to round out the project, create a `log4j.properties` file in `src/main/resources` so that your logger has some configuration. I used:

```
log4j.rootCategory=INFO, Cons

# log4j.logger.com.something=ERROR
log4j.logger.org.apache.jackrabbit=WARN

log4j.appender.Cons = org.apache.log4j.ConsoleAppender
log4j.appender.Cons.layout = org.apache.log4j.PatternLayout
log4j.appender.Cons.layout.ConversionPattern = %d{yyyy-MM-dd HH:mm:ss} %c{1} [%p] %m%n
```

