# TP noté : reconstruction TDM à vues limitées (ADMM / Chambolle-Pock)

Binôme : ENNOUMI – ELKIHEL (CentraleSupélec, semaine intensive S7)

Reconstruction d'images TDM avec seulement 30 angles de vue, par minimisation de
½‖Ax − b‖²_W + β‖Tx‖₁ sous contrainte x ≥ 0 (variation totale),
avec l'algorithme ADMM, puis deux améliorations : ρ adaptatif (Boyd et al. 2011, Wohlberg 2017)
et ADMM linéarisé (Nien & Fessler 2015).

## Contenu

| Fichier | Rôle |
|---|---|
| `tp_admm_cp.ipynb` | Notebook du TP, rédigé comme un compte rendu (en anglais) |
| `gradient.py` | Opérateur T de différences entre pixels voisins (TP précédent) |
| `XCAT2D_PETCT.mat` | Fantôme XCAT (image de référence x⋆) |
| `requirements.txt` | Bibliothèques Python nécessaires |
| `figures_presentation/` | Figures des résultats (ADMM, β, ρ, améliorations) |

## Lancer le notebook

```bash
python -m pip install numpy scipy matplotlib scikit-image torch jupyterlab
python -m jupyterlab
```

Pour utiliser un GPU NVIDIA, installer PyTorch avec CUDA :
`python -m pip install torch --index-url https://download.pytorch.org/whl/cu128`
