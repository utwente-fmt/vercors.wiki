```org
TODO @Bob
- where does synchronized go?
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
| Defining custom exceptions | Yes, but only if directly inheriting from one of: Exception, RuntimeException, Throwable, Error. This limitation is temporary. |
| JML `signals` | Yes |
| JML `signals_only` | No |

Support for exceptions is still being worked on currently. Progress on the implementation can be followed [here](https://github.com/utwente-fmt/vercors/pull/464).

# Java Exceptions

We will now discuss a basic artificial example of exception usage in Java. For a more thorough overview, we refer the reader to the Java tutorial on exceptions: <https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html>.

In the following code example, the `find` method determines if an array contains a specific integer value:

```java
class MyFind {
    public static boolean find(int[] xs, int value) throws Exception {
        for (int i = 0; i < xs.length; i++) {
            if (xs[i] == value) {
                return true;
            } else if (xs[i] < 0) {
                throw new Exception();
            }
        }

        return false;
    }

    public static void main(String[] args) {
        int[] myXs = int[3];
        myXs[0] = 1;
        myXs[1] = 10;
        myXs[2] = -3;
       
        try {
            find(myXs, 22);
        } catch (Exception e) {
            System.out.println("An error occurred");
        }
    }
}
```

However, if the `find` method encounters a negative array element while searching, it throws an exception. The fact the method throws an exception at all is indicated by the `throws Exception` modifier when the `find` methos is defined. Specifically, the exception is thrown by the `throw new Exception()` statement in the `find` method.

The thrown exception is handled in the `main` method by wrapping the call to `find` in a `try-catch` block. Whenever an exception is thrown within a `try-catch` block, the exception is passed to the `catch` block of the type of the exception matches the type of the `catch` block. This catch block can then handle the exception to allow the program to continue, or perform cleanup such that the program can exit safely. If none of the catch blocks can handle the exception, it is passed further up the call stack, possibly terminating the program if it is not caught and handled.

<!-- this should not be visible -->

# `signals`

```org
Discuss:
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

The signals clauses supported in VerCors are very similar to the signals clauses supported in JML (documented [here](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_9.html#SEC109)). 

## `signals_only`

The `signals_only` clause from JML (documented [here](http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_9.html#SEC110)) is not supported by VerCors. The clause `signals_only T1, T2;` can be simulated by adding two `signals` clauses as follows:

```java
//@ signals (T1 e) true;
//@ signals (T2 e) true;
```
