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

A

# Java Exceptions

B

# Signals

C
