VeyMont is a tool for verification of concurrent message passing programs. The tool has been build on top of VerCors.
VeyMont decomposes the global program from the input files into several local programs that can be executed in parallel.
The program from the input files has to adhere to the syntax of a 'global program'. Syntax violations result in VeyMont Fail messages.
The decomposition preserves the behaviour of the global program.
This implies that all functional properties proven (with VerCors) for the global program also hold for the local program.
Also, both global programs and their decomposed local programs are deadlock-free by construction.
Memory and thread safety can be checked by running VerCors on the file produced by VeyMont.

# User documentation.

## Installing and running VeyMont 

First build VerCors from source (as there has not been a release with VeyMont yet), following the instructions from the [README on GitHub](https://github.com/utwente-fmt/vercors).
Then run VeyMont by executing the following command:

```./bin/vct --veymont <filepath-to-output-file-for-local-programs> <filepath-to-global-program>```

Here ```<filepath-to-global-program>``` is the input file you provide to VeyMont, and ```<filepath-to-output-file-for-local-programs>``` is the name of the file VeyMont should write to. Both files need to be ```.pvl``` files. Example global programs can be found in ```examples/veymont-global-programs```.

## Using VeyMont for verifying concurrent message-passing programs

Please read the [paper](https://petravdbos.nl/publications/FM2021SubmissionVandenBosJongmans.pdf) that has been submitted to FM2021. In particular section 2 "Overview of the approach" walks the reader through an example. This section elaborates each of the following steps:

1. Write a global program in PVL (an input language of VerCors).
2. Add annotations to the global program for proving memory safety and func-
tional correctness.
3. Provide the global program to VerCors for verification. If verification fails, go
back to step 1 (incorrect global program) or step 2 (incorrect annotations).
4. Provide the verified global program to VeyMont for decomposition. If Vey-
Mont rejects, go back to step 1; if it accepts, it generates local programs.
5. Provide the local programs to VerCors for additional verification of memory
safety and thread safety (optional step).

More details on the syntax requirements to global programs are given in section 4.1 "Global programs" of the paper. The global programs from ```examples/veymont-global-programs``` are discussed in section 5 "Case studies".

# Developer documentation

VeyMont executes the following passes:
* **VeyMontStructCheck**
This pass checks whether the input file contains a global program of the required syntax, as described in section 4.1 "Global programs" of the paper, and adheres to syntactical conditions of 'well-formedness' and 'sufficiency', see section 4.3 "Checking well-formedness, well-behavedness, and sufficiency". In case of violation, VeyMont aborts with a VeyMont Fail message.
* **VeyMontTerminationCheck**
This pass checks whether any recursive method calls are used in the Main class and in the other classes. If so, then deadlock-freedom might not hold. If the Main class contains recursion, VeyMont aborts with a VeyMont Fail message, because the pass VeyMontLocalLTS cannot handle recursion in the Main class. In case of recursion in other classes, VeyMont issues a warning that deadlock-freedom cannot be guaranteed.
* **VeyMontDecompose**
This pass does most of the transformation of the actual decomposition of the global program into local programs, as given in section 4.2 "Local programs and decomposition", except for the addition of the barrier.await() calls that will be added by the pass VeyMontBarrier.
* **VeyMontLocalLTS**
This pass generates Labeled Transitions Systems (LTS) from the local programs (graph-representations of the control flow of the program), to check a well-behavedness condition, see section 4.3 "Checking well-formedness, well-behavedness, and sufficiency". If the condition does not hold, the decomposition was not valid, so VeyMont aborts with a VeyMont Fail message.
* **removeTaus**
This pass removes the occurences of TauAction in the local programs, as their only use was for checking  well-formedness in the previous pass.
* **removeEmptyBlocks**
This pass removes par-blocks that have no statements.
* **VeyMontBarrier**
This pass adds barrier.await() calls at if and while statements, initializes the barrier objects in the local program class constructors, and adds the necessary (permission and != null) annotations, as explained in section 4.2 "Local programs and decomposition".
* **VeyMontLocalProgConstr**
This pass adds the initialization of the channel objects, and the accompanying annotations to the pre-and post conditions of the local program class constructors.
* **VeyMontAddChannelPerms**
This pass adds the necessary (permission and != null) annotations for the channel objects to the pre-and post conditions and the loop invariants of all non-constructor methods.
* **VeyMontAddStartThreads**
This pass generates a class that initializes the barrier, channel and local program objects, and then forks and then joins the latter objects for executing the local programs in parallel.