# Latin Square Generator

Ce projet contient un algorithme simple en Python pour générer un **Carré Latin** de taille $n$.

## 🚀 Logique de l'algorithme
L'algorithme utilise une **permutation circulaire** (décalage cyclique) pour remplir la grille. 
La valeur de chaque case est calculée via la formule mathématique :
$$V_{i,j} = ((i + j) \bmod n) + 1$$

## 🛠️ Utilisation
Il suffit de modifier la variable `n` dans le script pour changer la taille de la grille.

```python
n = 5
# Lancez le script pour voir la magie opérer !