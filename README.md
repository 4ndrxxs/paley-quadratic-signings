# Quadratic signings of the Paley conference matrix

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#conference-and-near-hadamard-matrices). The related active repository addresses [near-Hadamard Problem 15](https://github.com/4ndrxxs/near-hadamard-problem-15).

Does every nonsingular binary quadratic form give a Paley diagonal signing that reaches four fifths of the Ehlich–Wojtas bound when its two projective roots, if present, receive opposite signs?

## Theorem

Yes for every finite field of order q ≥ 29 with q ≡ 1 modulo 4 and either orientation away from the roots. The proof reduces the forms to six signings and handles the eleven field orders below the uniform conference-matrix bound. The supplementary certificates check 108 explicit completed matrices over 18 fields.

## Proof

The main Lean files are listed in reading order.

- [PaleyRawStatement](verification/conference/paley-quadratics/certificates/PaleyRawStatement.lean)
- [PaleyAllOrders](verification/conference/paley-quadratics/certificates/PaleyAllOrders.lean)
- [PaleyBits109](verification/conference/paley-quadratics/certificates/PaleyBits109.lean)
- [PaleyBits113](verification/conference/paley-quadratics/certificates/PaleyBits113.lean)
- [PaleyBits121](verification/conference/paley-quadratics/certificates/PaleyBits121.lean)
- [PaleyBits125](verification/conference/paley-quadratics/certificates/PaleyBits125.lean)
- [PaleyBits137](verification/conference/paley-quadratics/certificates/PaleyBits137.lean)
- [PaleyBits149](verification/conference/paley-quadratics/certificates/PaleyBits149.lean)
- [PaleyBits157](verification/conference/paley-quadratics/certificates/PaleyBits157.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://doi.org/10.1002/sapm1933121311)
- [Reference 2](https://doi.org/10.4153/CJM-1967-091-8)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
