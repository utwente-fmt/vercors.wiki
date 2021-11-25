Rough key:

- Major refactor is 3+ days work
- Medium refactor is 1 day work
- Minor refactor is <1/2 day work, mostly trivial
- ? needs further investigation or discussion
- Obsolete can be removed, or what is left should be moved into a different pass.

| ✅ | Key | Description | Status | Notes |
| --- | --- | --- | --- | --- |
| ✅ | printPVL | print AST in PVL syntax | __Major refactor__
| ✅ | printC | print AST in C syntax | __Major refactor__
| ✅ | printJava | print AST in java syntax | __Major refactor__
| ☒ | checkHistory | rewrite process algebra class to check if history axioms are correct | __Major refactor__ | We should encode all proof obligations, with the ability to skip some if desired. Most importantly, we should be able to encode them together.
| ✅ | checkDefined | rewrite process algebra class to check if defined process match their contracts | __Major refactor__
| ✅ | importADTsAndRefEncode | reduce classes to single Ref class | __Major Refactor__ | The task of this pass should be to import ADTs. Encoding  `this` and fields should be a different pass altogether.
| ✅ | encodeParallelBlocks | Encoded the proof obligations for parallel blocks | __Major refactor__
| ✅ | simplifyQuantifiedIntegerRelations | simplify quantified relational expressions | __Medium refactor__
| ✅ | applyRewriteSystem | Apply a term rewrite system | __Medium refactor__ | Should be implementable with a few dozen lines, but we'll see.
| ☒ | encodeMagicWands | Encode magic wand proofs with abstract predicates | __Medium refactor__ | Consider restricting the syntax in magic wand proofs. I vote to drop the label syntax for naming wands, making a special syntax for wands instead.
| ☒ | inlineParallelAtomics | Inlines atomic blocks into inhales/exhales | __Medium refactor__ | Atomic itself is quite trivial, but investigation is needed for csl_invariant stuff. There is an issue for it I think.
| ☒ | kernelInvocationToMethodInvocation | Translate CUDA kernel invocation to regular method invocations | __Medium refactor__ | This should be joined with KernelBodyRewriter
| ☒ | openMPToParallelBlocks | Compile OpenMP pragmas to PVL | __Medium refactor__
| ✅ | loadExternalClasses | Resolve the library dependencies of a java program | __Medium refactor__ | Should be within the initial resolution of names somehow? Or should we allow unresolved names temporarily even after initial resolution?
| ☒ | tryThrowSignalsToGoto | Encodes exceptional control flow into gotos and exceptional contracts into regular contracts | __Medium refactor__
| ✅ | pointersToArraysLifted | rewrite pointers to arrays | Minor refactor | Consider making a separate ADT for pointers
| ☒ | checkAssignInPar | Ascertain that parallel regions do not have multiple threads assigning to the same local | Minor refactor | Consider moving to type check
| ☒ | stringClassToPrimitive | Translate the java String class to its internal type | Minor refactor
| ✅ | liftGhostCode | Lift ghost code to real code | Minor refactor | Consider splitting out with/then in before/after and given/yields syntactically
| ✅ | continueToBreak | Convert continues into breaks | Minor refactor
| ✅ | encodeCurrentThread | Encode references to current thread. | Minor refactor
| ✅ | desugarValidPointer | rewrite \array, \matrix, \pointer and \pointer_index | Minor refactor
| ✅ | desugarArrayOps | rewrite arrays to sequences of cells | Minor refactor | Array should be the nullable type of a disjoint sequence of cells, not something inbetween with Opt[Arr[Cell]].
| ✅ | encodeLockInvariantProof | Add the proof of the lock invariant to the end of every constructor | Minor refactor | Consider making the lock invariant of a class a separate syntactic element (I don't think you should be able to fold/unfold it manually)
| ✅ | adtOperatorsToFunctions | rewrite standard operators on sequences to function definitions/calls | Minor refactor
| ☒ | finalizeArguments | Make all method arguments final, i.e. not assigned to | Minor refactor
| ☒ | synchronizedToTryFinally | Convert synchronized to try-finally | Minor refactor
| ✅ | encodeForkLockWait | Encode PVL builtins for verification. | Minor refactor
| ✅ | inferADTElementTypes | Transform typeless collection constructors by inferring their types. | Minor refactor | At time of writing this syntax does not exist yet, but it should be able to leverage Type.leastCommonSupertype, so the logic for the type is already there.
| ✅ | inline | inlineInlineMethods | Minor refactor | IMO this should include the logic for pure methods. We can also consider expanding this to support inline processes.
| ☒ | stackLocationsToHeapLocations | lift declarations to cell of the declared types, to treat locals as heap locations. | Minor refactor | Should be easy to implement now. Consider the semantics of Havoc: I'm guessing that the heap location of havoced variables does not change in most languages.
| ✅ | inlineAssignmentToStatement | change inline assignments to statements | Minor refactor | This should probably be the same pass that encodes before/after
| ☒ | reduceQuantifierNesting | Removes nesting of quantifiers in chains of forall/starall and implies | Minor refactor | We could take a look at the set of passes that does stuff with quantifiers (and to what degree they want exactly one vs. all bindings).
| ✅ | inlineWithThenHints | move before/after instructions | Minor refactor | Merge with inlineAssignmentToStatement
| ☒ | introExcVar | Introduces the auxiliary sys__exc variable for use by exceptional control flow | Minor refactor
| ☒ | breakReturnToGoto | Rewrite break, return into jumps | Minor refactor
| ☒ | addRequirementSatCheck | insert satisfyability checks for all methods | Minor refactor
| ✅ | simplify | Simplify quantifications | Minor refactor | See the pass for rewrite system
| ☒ | printJavaToFile | Generate code | Minor refactor
| ☒ | switchToIfChain | Unfold switch to chain of if-statements that jump to sections. | Minor refactor
| ✅ | specifyImplicitLoopLabels | Insert explicit labels for break statements in while loops. | Minor refactor
| ☒ | propagateAbstractMethodContracts | Encode Java overloading and inheritance | Minor refactor
| ☒ | generateQuantifierTriggers | Specify trigger sets for quantifiers using simple heuristics | Minor refactor
| ☒ | inlinePatternsToTriggers | Explicit inline patterns to normal trigger syntax | Minor refactor
| ✅ | removeIgnoredElements | Filter specifications and statements ignored with spec_ignore | Minor refactor
| ☒ | applyCarbon | verify input with Carbon | Minor refactor
| ☒ | applySilicon | verify input with Silicon | Minor refactor
| ✅ | desugarADTOperators | rewrite PVL-specific ADT operators | Minor refactor
| ☒ | returnTypeToOutParameter | Replace return value by out parameter. | Minor refactor
| ☒ | breakReturnToExceptions | Rewrite break, return into exceptions | Minor refactor
| ✅ | collectDeclarations | reorder statements (e.g. all declarations at the start of a block | Minor refactor | Should be trivial (or a no-op?) with Scope
| ✅ | collectInnerDeclarations | move declarations from inside if-then-else blocks to top | Minor refactor | Consider moving everything to top level and using more Havoc.
| ☒ | actionHeaderToActionBlock | Translate an action block with a header to its dedicated node | Minor refactor
| ☒ | compileToJava | Compile PVL classes to Java classes | ? | I vote to drop this pass, or to significantly improve runtime support for PVL, because it is scarcely useful in this state.
| ☒ | learnSlowNodes | Learn unit times from counted AST nodes. | ? | Should not be difficult to implement, but unsure if we want to keep it.
| ☒ | simplifySums | replace summations with provable functions | ? | Should this be jspec? What is the relation with the vector and matrix functions and types?
| ☒ | countASTByNodeType | Count nodes. | ? | Idem, should we keep it?
| ☒ | encodeInheritanceToDomain | Add an ADT that describes the types and use it to implement instanceof | ? | Maybe we should just do it well? It almost seems that our approximation of inheritance is harder to deal with than a proper implementation...
| ☒ | encodeVectorBlocks | Encode vector blocks using the vector library | ? | I don't understand this part of VerCors
| ✅ | simplifyAux1 | Simplify expressions | ? | Investigate merging this to simplify.
| ☒ | deriveModifies | Derive modifies clauses for all contracts | ? | What is the use of this? It's not for processes...
| ☒ | propagateInvariants | propagate invariants | ? | Invariants have some weird duplicate status wrt par-blocks: should be investigated
| ☒ | inlineAtomicMethods | Encode CSL atomic regions with methods | ? | See also InlineAtomic
| ☒ | encodeKernelClass | Split kernels into main, thread and barrier. | ? | I don't know about this part of VerCors
| ☒ | removeConstructorsForChalice | ??? | ~Obsolete~
| ☒ | wrapTopLevelDeclarations | Move top-level declarations into a class | ~Obsolete~
| ✅ | sortWithThen | Put with/then statements in the correct place | ~Obsolete~ | If we agree to split out given/yields and before/after
| ✅ | flattenNestedExpressions | remove nesting of expression | ~Obsolete~ | Most operators are dropped, other functionality should be split out, and we should take a look at what we really need to do to get to Silver.
| ✅ | standardize | Standardize representation | ~Obsolete~ | Other than Empty perhaps, but that can live in some other pass.
| ☒ | generateQuantifierTriggersOld | Add triggers to quantifiers if possible | ~Obsolete~
| ☒ | dsinherit | rewrite contracts to reflect inheritance, predicate chaining | ~Obsolete~
| ✅ | checkTypes | run a basic type check | ~Obsolete~
| ☒ | checkAxioms | rewrite process algebra class to check if history axioms are correct | ~Obsolete~ | Should be folded into one pass, rather than a mutually exclusive one.
| ☒ | scaleAllPredicateApplications | scale every predicate invokation | ~Obsolete~ | There should be a pass that resolves minor syntactic differences between COL and Silver, see also the silver specific nodes.
| ✅ | checkTypesJava | run a Java-aware type check | ~Obsolete~
| ☒ | resolveTypeExpressions | Resolve type expressions | ~Obsolete~
| ☒ | optimizeForSilver | Optimize expressions for Silver | ~Obsolete~ | Should see where this is moved, maybe ADTOperators or so.
| ☒ | optimizeForChalice | Optimize expressions for Chalice | ~Obsolete~
| ☒ | dereferenceToFieldAccess | convert access expressions for histories/futures | ~Obsolete~
| ☒ | interpretMethodAnnotations | Interpret annotations | ~Obsolete~
| ☒ | removeUnusedExternMethods | Remove definitions from our internal C headers that are not used | ~Obsolete~
| ☒ | collectStaticFields | split classes into static and dynamic parts | ~Obsolete~ | This will be part of the machinery that transforms java classes to COL classes.
| ✅ | arrayNullValuesToNone | rewrite null values for arrays to None | ~Obsolete~ | We should write a utility that indicates automatic casts in a generic fashion (also Fraction -> Rational, null -> object type, etc.), and then this should follow in the array encoding.
| ☒ | splitCompositeDeclarations | put the base type in declarations | ~Obsolete~
| ☒ | dummy-InvariantsPropagatedHere | Dummy pass to remove InvariantsPropagatedHere | ~Obsolete~
| ☒ | pureMethodsToFunctions | translate pure methods to function syntax. | ~Obsolete~ | Should be in the inlining pass IMO.
| ☒ | encodePredicatesForChalice | encode required and ensured permission as ghost arguments | ~Obsolete~
| ✅ | addDefaultConstructor | Add the default constructor to classes without one | ~Obsolete~ | Should be part of initial Java -> COL class transformation.
| ☒ | preprocessForChalice | Pre processing for chalice | ~Obsolete~