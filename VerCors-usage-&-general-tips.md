## Information & Questions

If you're working on a project with **VerCors**, feel free to ask us about the **VerCors community chat**.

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

### Non-linear Arithmetic Solver

VerCors relies on SMT solvers such as **Z3** to check verification conditions.  
However, non-linear arithmetic is [generally undecidable](https://stackoverflow.com/questions/13898175/how-does-z3-handle-non-linear-integer-arithmetic).

**Example PVL code that does not verify:**

```pvl
requires x > 0 && a > 0 && n > 0 && x < n && x < a;
void f(int x, int a, int n) {
  assert a * x + x < a * n;
}
```

To enable Z3’s non-linear solver:

```bash
--prover-config:smt.arith.solver=6
```

With this option, the above example verifies.

---

## Debugging Flags

### View Backend Files

VerCors translates its inputs to the [Viper intermediate verification language](https://viper.ethz.ch/tutorial/).  When verification fails, and the error message doesn't help you, it might be useful to see the generated backend file and directly verify it using the [Viper plugin for VS Code](https://marketplace.visualstudio.com/items?itemName=viper-admin.viper).


To inspect the generated backend file, add the following flag:

```bash
--backend-file-base <outputFile>
```

This creates a file named `<outputFile>-0.vpr`.  
Often, it’s useful to also pass `--dev-no-sat` to not get superfluous verification errors about preconditions.

**Notes:**
- The Viper version between VerCors and the VS code plugin might be out of sync.
- The VS Code plugin has a 100-second timeout (can be disabled).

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
