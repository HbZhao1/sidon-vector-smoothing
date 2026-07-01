# Exact Certificate for a Finite Sidon Set Bound

This repository contains an exact rational certificate for the bound

\[
F(N) \leq N^{1/2}+0.94601N^{1/4}+O(1),
\]

where \(F(N)\) is the largest cardinality of a Sidon subset of
\(\{0,1,\ldots,N-1\}\).

## Requirements

Python 3.9 or later.

The verifier uses only the Python standard library.

## Verification

Run

```bash
python3 sidon_certificate.py
