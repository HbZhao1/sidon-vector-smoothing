# Vector-Valued Smoothing for Finite Sidon Sets

Code accompanying the paper **“Vector-Valued Smoothing for Finite Sidon Sets”**, proving

\[
F(N)\le N^{1/2}+0.9435\,N^{1/4}+O(1).
\]

## Files

- `sidon_certificate_8kernel.py` — exact rational verification of the eight-kernel certificate.
- `sidon_numerical_search.py` — exploratory \(R\)-scan at \(m=32\), \(L=4\).

## Exact verification

Requires Python 3 only.

```bash
python3 sidon_certificate_8kernel.py
```

The script checks all 129 covering inequalities and verifies

\[
\sqrt{ab}=0.943492590713545\ldots<0.9435.
\]

## Numerical scan

Requires NumPy and SciPy.

```bash
pip install numpy scipy
python3 sidon_numerical_search.py
```

This reproduces the stored floating-point values for \(R=1,\ldots,8\).  
The numerical search is exploratory; the proof uses only the exact rational certificate.
