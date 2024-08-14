VeyMont is a tool for verification of concurrent message passing programs, also called choreographies. It is implemented as an extension of VerCors.
VeyMont generates an implementation from a choreography using the endpoint projection. In this implementation, each endpoint is executed as a thread, and is responsible for a part of the choreography. When executed in parallel, the behaviour of the generated implementation is the same as the choreography. Essentially, this projection preserves functional correctness, which is proven with VerCors on the choreography, and guarantees deadlock-freedom. In addition, contracts written in proper form are preserved and projected to the proper endpoint. This allows re-verification of the generated implementation, decreasing the need to trust the implementation of VeyMont, as well as allowing modifications to the generated implementation.

In this section we will introduce the syntax of choreographies through a simple example. Then we will show how to verify it using the permission generation capabilities of VeyMont. Finally, we will introduce the syntax for choreographi contracts & permissions, and channel invariants. Using these, we will verify a property of the example.

# Publications

- The base theory of VeyMont: <https://doi.org/10.1007/978-3-030-99336-8_19>
- The first tool paper, introducing the base VeyMont implementation: https://doi.org/10.1007/978-3-031-27481-7_19
  - The artefact: https://doi.org/10.5281/zenodo.7410640
- The second tool paper, introducing the contract- and permission-preserving endpoint projection: _(published at iFM 2024, DOI pending)_
  - The artefact: https://doi.org/10.4121/93f68b2c-5f85-4afd-9679-5e92c634a1b0

# Choreography syntax

Choreographies are defined using the `choreography` keyword. They have a name, arguments, and a body. For example, the next code snippet defines a choreography named `Example`, and has two parameters, the integers `x` and `y`.

```
choreography Example(int x, int y) {
  // Empty body
}
```

The body of a choreography consists of endpoint definitions and a single run definition. Endpoint definitions have a name, a class type, and arguments. For example, we can add a `Store` class, that stores a single integer, and also an additional field for scratch space, and create two endpoints using the `Store` class. We initialize the endpoints with the `x` and `y` parameters from the main arguments of the choreography.


```
class Store {
  int v;
  int temp;

  constructor(int init) {
    v = init;
  }
}

choreography Example(int x, int y) {
  endpoint alex = Store(x);
  endpoint bobby = Store(y);
}
```

The `Store` class is a regular PVL class, for more information we refer the reader to the PVL documentation [here](https://github.com/utwente-fmt/vercors/wiki/PVL-Syntax-Reference). It is sometimes omitted in this documentation, but it should be included when verifying the choreography, as otherwise the program cannot be typechecked.

The run definition of a choreography contains the logic of the choreography, and determines the interactions between the endpoints. It is defined using the `run` keyword and a block of choreographic statements. The next example exchanges the two values using choreographic statements. First, each endpoint sends their `v` value to the `temp` field of the other endpoint using the `communicate` statement. Then, each endpoint copies the value in their `temp` fields to their `v` fields using `:=`, the choreographic assignment statement. The difference between choreographic assignment and regular assignment, is that a choreographic assignment may only read and write to memory that is owned by the endpoint being assigned to.

```
choreography Example(int x, int y) {
  endpoint alex = Store(x);
  endpoint bobby = Store(y);

  run {
    communicate alex.v -> bobby.temp;
    communicate bobby.v -> alex.temp;
    alex.v := alex.temp;
    bobby.v := alex.temp;
  }
}
```

# Using VeyMont: choreographic verification & permission generation

This example lacks contracts and permissions. However, it can still be verified, and an implementation can also be generated. This can be done using the following command:

```
$ vercors --veymont example.pvl --generate-permissions --veymont-output example_output.pvl
```

This command executes several steps:

- Permissions are generated according to the single-owner policy. This means that each endpoint owns its own fields, and is not allowed to read or write fields of other endpoints.
- The choreography is verified. This succeeds, as the program is memory safe: each endpoint only reads and writes its own fields.
- An implementation is generated using the endpoint projection. All generated permissions are projected to the endpoint that contains the field referenced in the permissions. As the `--veymont-output` is also present, the implementation is also written to the path given.
- The generated implementation is verified. This again verifies, as expected, because the choreography verified as well.

If you want to use only one of these steps, you can use the `--choreography`, `--generate`, and `--implementation` flags, respectively, to make veymont skip the other steps.

# Channel invariants & choreographic contracts
