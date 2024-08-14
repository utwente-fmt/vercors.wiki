VeyMont is a tool for verification of concurrent message passing programs, also called choreographies. It is implemented as an extension of VerCors.
VeyMont generates an implementation from a choreography using the endpoint projection. In this implementation, each endpoint is executed as a thread, and is responsible for a part of the choreography. When executed in parallel, the behaviour of the generated implementation is the same as the choreography. Essentially, this projection preserves functional correctness, which is proven with VerCors on the choreography, and guarantees deadlock-freedom. In addition, contracts written in proper form are preserved and projected to the proper endpoint. This allows re-verification of the generated implementation, decreasing the need to trust the implementation of VeyMont, as well as allowing modifications to the generated implementation.

# Publications

- The base theory of VeyMont: <https://doi.org/10.1007/978-3-030-99336-8_19>
- The first tool paper, introducing the base VeyMont implementation: https://doi.org/10.1007/978-3-031-27481-7_19
  - The artefact: https://doi.org/10.5281/zenodo.7410640
- The second tool paper, introducing the contract- and permission-preserving endpoint projection: _(published at iFM 2024, DOI pending)_
  - The artefact: https://doi.org/10.4121/93f68b2c-5f85-4afd-9679-5e92c634a1b0