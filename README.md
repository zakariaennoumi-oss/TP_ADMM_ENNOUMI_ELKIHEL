# Sparse-view CT reconstruction with ADMM

Reconstructing a CT slice from only 30 projection angles, using total variation (TV) and three versions of ADMM.

Zakaria Ennoumi, Abdessamad Elkihel (CentraleSupélec)

## Problem

With 30 angles we get 7 680 noisy measurements for a 256×256 image (65 536 unknowns), so the data alone do not determine the image. We solve

$$\hat x = \arg\min_{x \ge 0}\ \tfrac12 \|Ax - b\|_W^2 + \beta \|Tx\|_1$$

where $A$ is the projector, $W = \mathrm{diag}(y)$ weights each ray by its photon count, and $T$ takes the differences between neighbouring pixels. The TV term $\|Tx\|_1$ keeps edges sharp while removing noise in flat regions.

## Methods

- **Baselines:** no penalty, quadratic penalty and Huber penalty, minimised with Adam.
- **ADMM:** splitting $z = Tx$, with soft thresholding for the $z$ step and 10 Adam steps for the $x$ step.
- **ADMM with adaptive ρ:** ρ is updated from the primal and dual residuals (Boyd et al. 2011, Wohlberg 2017).
- **Linearized ADMM:** the method of Nien & Fessler (2015), with one data gradient per iteration.

## Results

| Method | Data gradients | Time (GPU) | Relative error |
|---|---|---|---|
| No penalty | 1000 | 42.3 s | 0.1152 |
| Quadratic | 1000 | 43.6 s | 0.1145 |
| Huber | 1000 | 45.8 s | 0.0881 |
| ADMM + TV | 1000 | 44.1 s | 0.0847 |
| ADMM + adaptive ρ | 1000 | 40.5 s | 0.0835 |
| Linearized ADMM (Nien & Fessler) | 500 | 25.4 s | **0.0740** |

![ADMM and its improvements](comparison_figures/06_admm_vs_improvements.png)

![Summary of the errors](comparison_figures/08_summary.png)

The noise is random, so the errors change slightly from one run to another.

## Repository

| File | Content |
|---|---|
| `ct_reconstruction_admm.ipynb` | Main notebook: theory, code, results and discussion |
| `difference_operator.py` | NumPy version of the operator $T$ |
| `XCAT2D_PETCT.mat` | XCAT phantom used as ground truth |
| `requirements.txt` | Python dependencies |
| `comparison_figures/` | Comparison figures (data, β and ρ studies, improvements, convergence, summary) |

## Running the notebook

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

For an NVIDIA GPU, install PyTorch with CUDA:
`python -m pip install torch --index-url https://download.pytorch.org/whl/cu128`

The notebook also runs on CPU.

## References

1. S. Boyd et al. *Distributed optimization and statistical learning via the alternating direction method of multipliers.* Foundations and Trends in Machine Learning, 2011.
2. B. Wohlberg. *ADMM penalty parameter selection by residual balancing.* arXiv:1704.06209, 2017.
3. H. Nien, J. A. Fessler. *Fast X-ray CT image reconstruction using a linearized augmented Lagrangian method with ordered subsets.* IEEE TMI, 2015.
