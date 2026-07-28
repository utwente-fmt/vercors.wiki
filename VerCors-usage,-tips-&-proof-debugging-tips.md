# VerCors usage & tips

If you're working on a project with **VerCors**, you’re welcome to join the **VerCors community chat**.
Feel free to ask any question, big or small. The chat is an informal place to get help and lowers the barrier to getting started.
Shoot a message to [vercors@lists.utwente.nl](mailto:vercors@lists.utwente.nl) so we can invite you!

---

## Getting VerCors Up and Running

The latest features are available on the **`dev` branch**, which is generally quite stable. However, you can also opt for a **release version**.

### Release Installation

- Download the latest release (**2.3.0** at the time of writing).
- Unzip the archive and run:

```bash
bin/vct --version
```

to check if it works.

### Compile from Source

Follow the instructions in the **README** from the Git repository.

---

## General Usage

To verify a file:

```bash
vct <inputFile>
```

---

## Commonly Used Flags

- `--help` – Displays all available options.

---

### Backend Selection

By default, VerCors uses the **Silicon backend**, which is based on symbolic execution.

Alternatively, you can use the **Carbon backend**:

```bash
--backend carbon
```

Carbon generates verification conditions and passes them to **Boogie**.  
In most cases, **Silicon** is the best option, but sometimes Boogie can be more powerful.

---

### Watch Mode

Enable watch mode with:

```bash
--watch
```

This allows VerCors to automatically verify the specified file after edits.  
It greatly speeds up parsing after the first run and is **highly recommended**.

---

## Advanced Verification Flags

### Detection of Unsound Preconditions

Flag:

```bash
--dev-no-sat
```

Turns off detection of unsound preconditions.  
Not needed for general use, but may help if you have many `forall` statements and verification is slow.

**Java Example:**

```java
class C {
    //@ requires 1 == 2; // <-- Normally this causes an error; --dev-no-sat turns this off    
    void m() { }
}
```

---

### Disable consistency checks

Flag:

```bash
--dev-unsafe-optimization
```

Turns of internal checks, which can greatly decrease running time especially for larger files. Implies `--dev-no-sat`.
This does not impact the result of the verification result, however when errors occur they are mostly less readable.

---

### Non-linear Arithmetic Solver

VerCors relies on SMT solvers such as **Z3** to check verification conditions.  
However, non-linear arithmetic is [generally undecidable](https://stackoverflow.com/questions/13898175/how-does-z3-handle-non-linear-integer-arithmetic).

**Example PVL code that does not verify:**

```java
requires x > 0 && a > 0 && n > 0 && x < n && x < a;
void f(int x, int a, int n) {
  assert a * x + x < a * n;
}
```

If you are working with non-linearity, we suggest to enable Z3’s non-linear solver with the following flag:

```bash
--prover-config:smt.arith.solver=6
```

With this option, the above example verifies.

---

## Debugging Flags

### View Backend Files

VerCors translates its inputs to the [Viper intermediate verification language](https://viper.ethz.ch/tutorial/). When verification fails, and the error message doesn't help you, it might be useful to see the generated backend file and directly verify it using the [Viper plugin for VS Code](https://marketplace.visualstudio.com/items?itemName=viper-admin.viper).

To inspect the generated backend file, add the following flag:

```bash
--backend-file-base <outputFile>
```

This creates a file named `<outputFile>-0.vpr`.  
Often, it’s useful to also pass `--dev-no-sat` to not get superfluous verification errors about preconditions.

> [!Note] The Viper version between VerCors and the Viper VS code plugin might be out of sync.
> The Viper VS Code plugin has a 100-second timeout (can be disabled).

---

### View Output Before/After Internal Passes

Flags:

```bash
--output-before-pass:<pass>=<path>
--output-after-pass:<pass>=<path>
```

Shows the internal AST before and after a pass.  
Run:

```bash
vct --help-passes
```

to list all pass names.

---

## Starter Example Files

Located in the `example` folder:

- `concepts/basic/BasicAssert.java`
- `concepts/parallel/block-par.pvl`
- `demo/demo1.pvl`, `demo/demo2.pvl`

Additional examples are available in the **wiki/tutorial**.

## Proof debugging

Often you will not write a specification, which immediately proves your code correct. In this section we suggest some general proof debugging steps to help you in the progress. We suggest using the `--watch` flag as mentioned above for these.

Dafny, a similar verifier but not based on separation logic, also has a useful [section on proof debugging](https://dafny.org/dafny/DafnyRef/DafnyRef#sec-verification-debugging). Most tips are also applicable to VerCors.

### Using assert, assume, inhale and exhale

#### Different branches

Suppose you want to verify code with the following structure.

```java
 requires A;
 ensures B;
void f(...) {
  if(...){
    ...
  } else if(...) {
    ...
  } else {
    ...
  }
}
```

And the ensure annotation fails, but you do not know for which branch. This can be discovered as follows.

```java
 requires A;
 ensures B;
void f(...) {
  if(...){
    ...
    assert B; // First branch passes
  } else if(...) {
    ...
    assert B;  // Second branch passes
  } else {
    ...
    assert B;  // Throws verification error, so apparently the error was here.
  }
}
```

#### Inserting `assume false` for faster answers

After an `assume false` is placed, all verification conditions afterwards, within the same path, pass vacuously. Typically this allows verification to be faster when building up a proof. For example:

```java
 requires A;
 ensures B;
void f(...) {
  if(...){
    assume false; // This branch is skipped
    ...
  } else if(...) {
    assume false; // Just like this branch
    ...
  } else {
    ... // This branch is still verified.
  }
}
```

#### Checking if code is reached

Sometimes, it might be unclear if code is actually reached. It could be that the path conditions are formed in such a way that this is impossible. Placing `assert false` will only throw an assertion error if this is reached.

```java
 requires A;
 ensures B;
void f(...) {
  if(...){
    ...
  } else if(...) {
    assert false; // If this doesn't raise an assertion error, apparently this code is not reached.
    ...
  } else {
    ... 
  }
}
```

#### Using inhale and exhale to model a complex problem

Sometimes a proof fails deep down some nested statements. It can than be easier to model the program using inhales and exhales to see what is going, with less complex verification conditions.
For example, in the following we build up an arbitrary array, which we can then modify

```java
void test(){
 int[] A;
 assume A != null && A.length == 32;
 inhale (\forall* int i; 0<=i && i<32; Perm({:A[i]:}, write));
 assume (\forall int i; 0<=i && i<32; {:A[i]:} > 0);
  loop_invariant... // For loop which modifies the array, you want to check
 for (int i=0; i<32;i++) {
   ....
 }
}
```
