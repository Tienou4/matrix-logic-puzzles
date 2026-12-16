# Carrés latins en Python

Un petit script qui construit un carré latin de taille n : chaque nombre de 1 à n apparaît une seule fois par ligne et par colonne.

```
1  2  3  4  5
2  3  4  5  1
3  4  5  1  2
4  5  1  2  3
5  1  2  3  4
```

## Comment ça marche

Chaque ligne est la précédente décalée d'une case. La case (i, j) vaut `((i + j) % n) + 1`.

## Lancer le script

```sh
python3 test.py
```

La taille se règle avec la variable `n`, en haut du fichier.

---

[Brayanne Ulrich](https://github.com/Tienou4), élève-ingénieur en cybersécurité à l'INSA Centre Val de Loire (filière STI). Je cherche une alternance de 2 ans dès septembre 2027 : [LinkedIn](https://www.linkedin.com/in/ulrich-tienou).
