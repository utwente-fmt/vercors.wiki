This page discusses the language features of PVL, the Prototypal Verification Language of VerCors. The language is similar to Java, so it has classes, methods, etc. It doesn't have modifiers like public and private. This language is used for research too, so some special constructs like the [par-block](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Parallel-Blocks) have been added to it. This section elaborates on the basic language features of PVL. The more advanced features are described in later sections.

## Basic types and expressions

Currently, VerCors supports the types ```int```, ```boolean```, and ```void``` (for return types of methods). Identifiers, e.g. variables and method names, can consist of the characters a-z, A-Z, 0-9 and \_. However, they must start with a letter (a-z, A-Z). Note that the following words are reserved and can therefore **not** be used as identifiers: create, action, destroy, send, recv, use, open, close, atomic, from, merge, split, process, apply, label, \result, write, read, none, empty and current_thread.

### Identifiers



* You can write single-line or multi-line comments as follows:
```
// This is a single-line comment
/* 
    This is a 
    multi-line comment 
*/
```
* Lines in PVL should end with a semi-colon `;`.

## Classes, fields, methods

* The keyword `this` is used to refer to the current object.
* A program is typically defined within a `class`:
```
class ClassName {
    // Here you can add any constructors, class variables and method declarations
}
```

## Control flow: return, if, while, for





