VeyMont is a tool for verification of concurrent message passing programs. VeyMont has been build on top of VerCors.

# User documentation.

## Installing and running VeyMont 

First build VerCors from source, following the instructions of [README on GitHub](https://github.com/utwente-fmt/vercors).
Then run VeyMont by executing the following command:

```./bin/vct --veymont <filepath-to-output-file-for-local-programs> <filepath-to-global-program>```

Here ```<filepath-to-global-program>``` is the input file you provide to VeyMont, and ```<filepath-to-output-file-for-local-programs>``` is the name of the file VeyMont should write to. Both files need to be ```.pvl``` files. Example global programs can be found in ```examples/veymont-global-programs```.

## Constructing a global program

See the [paper](https://petravdbos.nl/publications/FM2021SubmissionVandenBosJongmans.pdf) that has been submitted to FM2021.

# Developer documentation

VeyMont executes the following passes:
* VeyMontStructCheck
* VeyMontTerminationCheck
* VeyMontDecompose
* VeyMontLocalLTS
* removeTaus
* removeEmptyBlocks
* VeyMontBarrier
* VeyMontLocalProgConstr
* VeyMontAddChannelPerms
* VeyMontAddStartThreads