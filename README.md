# Exact Certificate for a Finite Sidon Set Bound

This repository contains the exact rational certificate for

$$
F(N)\le N^{1/2}+0.94601N^{1/4}+O(1).
$$

## Requirements

Python 3.9 or later. No external packages are required.

## Verification

Run

```bash
python3 sidon_certificate.py
```

The program verifies, using exact rational arithmetic:

- both probability kernels;
- all 129 covering inequalities;
- the exact values of \(a\) and \(b\);
- the inequality

$$
ab<\left(\frac{94601}{100000}\right)^2.
$$

Hence

$$
\sqrt{ab}=0.9460052022107825\ldots<0.94601.
$$

## SHA-256

```text
51a67f6ac3444dfd15711c7e2710590ab348ed63a2c71732c4fa60c65dcba4e9
```

The associated manuscript is titled *Vector-Valued Smoothing for Finite Sidon Sets*.
