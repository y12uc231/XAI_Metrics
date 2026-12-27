# Comparing distributions with KL divergence

A pair of exploratory notebooks on distribution comparisons for explainability research. Start with [Statistical Metrics](Statistical%20Metrics.ipynb), which compares two discrete distributions and plots two normal densities.

## Try the discrete example

The first cell defines `P` and `Q`. In a Python notebook with NumPy and SciPy, use the following calculation to see how the direction changes the result.

```python
from scipy.special import rel_entr

P = [0.05, 0.10, 0.20, 0.05, 0.15, 0.25, 0.08, 0.12]
Q = [0.30, 0.10, 0.20, 0.10, 0.10, 0.02, 0.08, 0.10]
print(rel_entr(P, Q).sum(), rel_entr(Q, P).sum())
```

The two values are about **0.590** and **0.498** nats. Look at the sixth entry. An event carrying a quarter of the mass in `P` carries only two percent in `Q`. That mismatch gets a different weight when the arguments are reversed.

## Two details to check

- **Logarithm base.** SciPy's `rel_entr` uses natural logarithms and gives contributions in nats. The first handwritten function uses bits and needs `from math import log2`. A later cell redefines the function, so run the versions separately when comparing them.
- **Grid spacing.** The Matplotlib and seaborn example samples densities on a grid. Multiply the sum of the density contributions by the grid spacing to approximate the continuous integral. Halve the spacing and check whether your estimate stays stable.

[PDF for Mixture of Gaussians](PDF%20for%20Mixture%20of%20Gaussians.ipynb) is a short reading note on sampling mixtures. The density calculation remains an open exercise.

[MIT license](LICENSE)
