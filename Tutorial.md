**Welcome** to the VerCors tutorial!
In this tutorial, we will look at what VerCors is, what it can do, and how _you_ can use it.

VerCors is a toolset for software verification.
It can be used to reason about programs written in Java, C, OpenCL and PVL, which is a _Prototypal Verification Language_ that is developed alongside VerCors and often used to demonstrate and test the capabilities of VerCors.

In this tutorial, we will first take a brief look at where VerCors fits into the bigger picture of software verification.
As this is only a brief introduction, we recommend that readers who are new to software verification start with the chapter [Background](https://github.com/utwente-fmt/vercors/wiki/Background), which explains the main terms used below.
Then, we will discuss the syntax of [PVL](https://github.com/utwente-fmt/vercors/wiki/Prototypal-Verification-Language) and [Specifications in VerCors](https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax).
Once we have a basic idea of how things work, we look at several more advanced concepts, either of VerCors itself (for example [predicates](https://github.com/utwente-fmt/vercors/wiki/Predicates)) or of the input languages (for example [inheritance](https://github.com/utwente-fmt/vercors/wiki/Inheritance)).
You can find an overview of the chapters on the right.

> [!NOTE]
> If you mainly want to learn the annotation language, start with the background chapter and then continue with the PVL and specification chapters.

# VerCors

VerCors is a verification tool that uses _static analysis_ to prove _(partial) correctness_ of a given piece of code.
It requires users (e.g. software developers) to add _annotations in the code_, which specify the expected behaviour.
The chapter [Specification Syntax](https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax) of this tutorial describes the syntax for these annotations.
VerCors particularly targets parallel and concurrent programs, using the permission-based _Concurrent Separation Logic (CSL)_ as its logical foundation.
CSL is a program logic that has a strong notion of _ownership_ in the form of _(fractional) permissions_:
A thread can only read from, or write to, shared memory if it owns enough permission to do so.
<!-- proselint-ignore -->
An advantage of concurrent separation logic is that, due to the explicit handling of ownership, we get properties like data-race freedom and memory safety for free; these properties are consequences of the soundness argument of the logic.
A disadvantage is that it causes significant overhead because permissions must be tracked explicitly.
Therefore, if you only wish to verify sequential algorithms, it may be worthwhile to look at alternative tools such as [OpenJML](http://www.openjml.org/) and [KeY](https://www.key-project.org/), which do not use CSL as their logical foundation.
For more info on CSL, ownership and permissions, see the chapter [Permissions](https://github.com/utwente-fmt/vercors/wiki/Permissions).

VerCors' analysis is _modular_, proving each method in isolation:
Each method has a contract specifying the pre-conditions that must be met before calling the method, and the post-conditions that are certain when the method call finishes.
Analysis of a method body happens solely based on the contract, not considering any actual calling environments.
<!-- proselint-ignore -->
While VerCors currently supports Java, C (including OpenMP), OpenCL and PVL, it is designed to be extendable, in the sense that support for other input languages with parallel and concurrent language constructs (for example C#) can be added without much difficulty.
For that, the aim for VerCors is to allow reasoning over many different general concurrency structures, like statically scoped concurrency (e.g. GPU kernels), dynamically scoped concurrency (e.g. fork/join parallelism), and automated parallelism (e.g. programs that are automatically parallelised using OpenMP).

> [!Important] By default VerCors checks only for _partial correctness_, meaning that if the program terminates, then it satisfies its post-conditions. Only when `decrease` clauses are added, an attempt is made to proof termination of the program. More information on that in the chapter on [Termination](https://github.com/utwente-fmt/vercors/wiki/Termination)

It is worth noting that VerCors is not the only tool that can perform static verification on annotated programs; there are actually many tools that can do a similar job.
Examples of such tools are: [Dafny](http://research.microsoft.com/dafny), [OpenJML](http://www.openjml.org/), [KeY](https://www.key-project.org/), [VeriFast](https://github.com/verifast/verifast), and [VCC](https://research.microsoft.com/vcc).
However, VerCors distinguishes itself by focusing on _different parallel and concurrent language constructs_ (e.g. Dafny, OpenJML, and KeY only allow verifying sequential programs) across _various high-level programming languages_ (e.g. VCC only allows verification of C programs).
Moreover, VerCors is not designed to be language-dependent, and instead focusses on verification techniques for _general_ concurrency patterns.

Internally, VerCors uses the [Viper backend](https://www.pm.inf.ethz.ch/research/viper.html), which in turn uses the SMT solver [Z3](https://github.com/Z3Prover/z3).
![VerCors architecture](https://vercors.ewi.utwente.nl/images/vct-arch-narrow_edit.png)
