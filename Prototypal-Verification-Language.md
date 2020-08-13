This page discusses the language features of PVL, the Prototypal Verification Language of VerCors. The language is similar to Java, so it has classes, methods, etc. It doesn't have modifiers like public and private. This language is used for research too, so some special constructs like the [par-block](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Parallel-Blocks) have been added to it. This section elaborates on the basic language features of PVL. The more advanced features are described in later sections.

## Basic types and expressions

Currently, VerCors supports the types ```int```, ```boolean```, and ```void``` (for return types of methods). Identifiers, e.g. variables and method names, can consist of the characters a-z, A-Z, 0-9 and \_. However, they must start with a letter (a-z, A-Z). The following words are reserved and can therefore not be used as identifiers: 

```create, action, destroy, send, recv, use, open, close, atomic, from, merge, split, process, apply, label, \result, write, read, none, empty, current_thread```

Standard operators can be used to form expressions from values and variables of type ```int``` or ```boolean```:
* boolean operators: ```&&, ||, !, ==>, ==, !=, <, <=, >, >=```
* arithmetic operators: ```+, -, *, /, ++, --```
* if-then-else expression: ```b ? e1 : e2``` where b is a boolean expressions, and e1 and e2 are expressions of the same type

Other expressions:
* Create new object: ```new T(...)``` where ```T(...)``` is defined by the constructor of class ```T```
* Create an array: ```new T[i]``` where ```T``` is a type (so ```int```, ```boolean```, or a class ```T```) and ```i``` a non-negative integer.


## Control flow: return, if, while, for

PVL statements end with a semi-colon `;`.

Single line comments are preceded by ```//```, multiline comments are put between ```/*``` and ```*/```.

## Classes, fields, methods

* The keyword `this` is used to refer to the current object.
* A program is typically defined within a `class`:
```
class ClassName {
    // Here you can add any constructors, class variables and method declarations
}
```





