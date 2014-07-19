Recently at work we were talking about being able to process large configuration files from legacy applications where the config file had a fairly simple text-based format. One of my co-workers mentioned that you could probably just run the configuration file like a Groovy script and just handle the `missingMethod()` calls and use them to populate a configuration object. This sounded like an interesting little task to play with so I threw together a basic implementation - and it's actually easier than I thought.

To start out with, we need a configuration holder class, which we'll just call `Configuration`:

```groovy
class Configuration {
    String hostName
    int port
    Headers headers
}
```

Say we are collecting configuration information for some sort of HTTP request util or something, it's a contrived example, but shows the concept nicely. The `Headers` class is a simple delegated builder in itself, and looks like:

```groovy
@ToString(includeNames=true)
class Headers {
    Map<String,Object> values = [:]

    static Headers headers( Closure closure ){
        Headers h = new Headers()
        closure.delegate = h
        closure()
        return h
    }
    
    void header( String name, value ){
        values[name] = value
    }
}
```

I won't explain much about the `Headers` class, other than it takes a closure and delegates the method calls of it onto a `Headers` instance to populate it. For our purposes it just makes a nice simple way to show closure usage in the example.

