VerCors supports extracting tests from the tutorial and automatically running the extracted tests. The following syntax is recognized in the tutorial. For example usages of this syntax, see the chapter of [Axiomatic Data Types](https://github.com/utwente-fmt/vercors/wiki/Axiomatic-Data-Types).

# Self-contained code blocks

Testcases defined by template, e.g.:

``````markdown
<!-- testBlock Fail -->
```java
assert false;
```
``````

There are three possible code block annotations:
- `testBlock` wraps the code in a method and class
- `testMethod` wraps the code in a class
- `test` returns the code as is

`testBlock` and `testMethod` are compatible with Java and PVL.

The case name of the generated test is derived from the heading structure.
  
# Snippets

A testcase consisting of custom snippets, e.g.:

``````markdown
<!-- standaloneSnip smallCase
//:: cases smallCase
//:: verdict Fail
class Test {
void test() {
-->


This example will **fail**:

<!-- codeSnip smallCase -->
```java
assert false;
```

<!-- standaloneSnip smallCase
}
}
-->
``````
