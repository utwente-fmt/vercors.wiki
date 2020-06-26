```org
TODO @Bob
- make small tutorial snippet for the Prototypical Verification Language chapter
- add goto/label to syntax table

Discuss:
- Concrete support
    - Java only
    - Java elements: throw, catch, throws, finally
    - Specificaton elements: Signals
    - Defining own exceptions
        - must inherit directly from exception, runtime-exception, throwable, error
    - Not: multi-catch (need more inheritance support)
    - Link to PR listing support progress
- Basic overview of primitives supported for Java
    - try/catch catches exceptions
    - throw throws an exception
    - throws lists exceptions a method can throw. checked is mandatory, unchecked not
    - finally is always executed inbetween
- Signals
    - link JML
    - declares post-condition in case exception is thrown
    - can be both checked and unchecked
        - checked requires throws as well
    - signals_only is not supported (maybe ref thesis here?)
    - Does not mean that the signals condition always implies an exception!
        - example
        - regular postconditions can be used to work around this
    - VerCors assumes every exception that is thrown is declared
        - i.e. no "unexpected" runtime exceptions
            - this is allowed in java
        - this can be modeled by adding signals runtimeexception
```

This section discusses support for exceptions in VerCors. First the support that is currently implemented and support that is still being worked on is listed. Then a brief summary of exceptions in Java is given. Finally, we discuss the `signals` contract clause, which models exceptions in VerCors.

# Support

VerCors currently only supports Java exceptions. They are not supported in PVL. We also do not support signal handlers in C. The table below lists which facets of exceptions in Java are currently supported in VerCors.

| Feature | Supported |
| ------- | --------- |
| `throw` | Yes |
| `throws` | Yes |
| `try-catch` | Yes |
| `try-finally` | Yes |
| `try-catch-finally` | Yes |
| `try-with-resources` | No |
| Multi-catch | No |
| JML `signals` | Yes |
| JML `signals_only` | No |

Support for exceptions is still being worked on currently. Progress on the implementation can be followed [here]<https://github.com/utwente-fmt/vercors/pull/464>.

# Java Exceptions

B

# Signals

C
