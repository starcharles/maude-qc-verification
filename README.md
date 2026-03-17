# Formal Verification of Quantum Arithmetic Circuits

## Basic Definitions of Quantum Computing Rules

- [CPX](./src/cpx.maude)
  - complex numbers
- [QC](./src/qc.maude)
  - quantum computing specifications
    - DIRAC: basic definition of qubits in vector.
    - MAT: Matrix operations in qunatum mechanics.
    - QC: Quantum Computing basic behaviors.

## Quantum Circuit List

[Quantum Circuit List](./src/circuits/README.md)

## Structure of Quantum Circuits and Common Functions Directory

- Quantum circuits and common functions are located at `src`.

```bash

src
|
|-- circuits/
|-- common/
|-- cpx.maude
|-- qc.maude
```

## Quantum Circuits Deatails

[Quantum Circuits Details](./src/circuits/circuits.md)

## Tests

- Test files for circuits and common functions are located at `tests`.

```bash

tests
|
|-- circuits
|   |-- add/
|   |-- sub/
|   |-- ctrl-multi-swap/
|   |-- ...
|-- common
|   |-- bit-list/
|   |-- ...
|-- ...
```

## Verifications of Quantum Circuits

- code for verify(N) is located at `verifications/verify.maude`.
  - `verify(N)`: verifies 1 to N bits input qubit circuits each verifies the every compbinations of input vectors.

```bash

verifications
|
|-- circuits
|   |-- add
|   |-- sub
|   |-- ctrl-multi-swap
|   |-- ...
|-- verify.maude(common file for verifications)
```

```bash

cd verifications/add/


maude verify.maude
```

- This executes the verification for the add circuit.

```bash

# For n=2 and n=3, the verification should be true.
red verify(2) . => true
red verify(3) . => true
```
