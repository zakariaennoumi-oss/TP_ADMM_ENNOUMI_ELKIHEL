# TP noté : reconstruction TDM à vues limitées (ADMM / Chambolle-Pock)

Binôme : ENNOUMI – ELKIHEL (CentraleSupélec, semaine intensive S7)

Reconstruction d'images TDM avec seulement 30 angles de vue, par minimisation de
½‖Ax − b‖²_W + β‖Tx‖₁ sous contrainte x ≥ 0 (variation totale),
avec l'algorithme ADMM ou Chambolle-Pock.

## Contenu

| Fichier | Rôle |
|---|---|
| `tp_admm_cp.ipynb` | Notebook du TP |
| `gradient.py` | Opérateur T de différences entre pixels voisins (TP précédent) |
| `XCAT2D_PETCT.mat` | Fantôme XCAT (image de référence x⋆) |
| `tp_admm_cp.pdf` | Énoncé |

## Lancer le notebook

```bash
python -m pip install numpy scipy matplotlib scikit-image torch jupyterlab
python -m jupyterlab
```

Pour utiliser un GPU NVIDIA, installer PyTorch avec CUDA :
`python -m pip install torch --index-url https://download.pytorch.org/whl/cu128`
