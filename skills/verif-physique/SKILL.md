---
name: verif-physique
description: Vérifier les calculs d'une application de dosimétrie (dose externe/interne) en lançant ses tests de référence et en ne remontant que les écarts. À utiliser après toute modification d'une formule, d'un coefficient ou d'une donnée.
---

# Vérification physique des calculs de dose

But : prouver qu'un changement n'a pas faussé les calculs, en lisant le moins possible.

## Prérequis dans le dépôt
- Des tests de référence exécutables (ex. `tests/*.js` pour Node, `tests/test_*.py` pour Python) qui affichent une ligne par cas : `OK` ou `ÉCART`, avec la valeur obtenue et la référence.
- Les tables de coefficients sous forme de données (JSON/CSV), pas seulement en PDF.
- Facultatif : un fichier `ECARTS_ACCEPTES.md` listant les écarts connus et justifiés.

## Procédure
1. Lancer les tests en masquant les lignes OK, par exemple : `node tests/reference.js 2>&1 | grep -v '^OK'`.
2. Aucun ÉCART ni erreur : répondre en une ligne « N cas OK ».
3. Pour chaque ÉCART : donner le cas, la valeur obtenue, la référence, l'écart en %, et la cause probable (coefficient, unité, filiation, géométrie, date de référence). Ouvrir seulement la fonction concernée, pas tout le code.
4. Ignorer les écarts listés dans `ECARTS_ACCEPTES.md`, sauf si leur valeur a changé.
5. Après correction, relancer seulement le test en échec.

## Écrire un cas de référence
- Chaque nouvelle formule ou nouveau coefficient arrive avec au moins un cas de test dont la source est citée (document, page, tableau).
- Tolérance de 0,1 % pour un calcul analytique ; plus large seulement si elle est justifiée dans le test.
- Ajouter des tests de cohérence : limites (géométrie qui tend vers un point), monotonie (distance, épaisseur d'écran), décroissance radioactive (une période = facteur 1/2).

## Ne pas faire
- Ne pas relire les PDF de référence : utiliser les tables de données.
- Ne jamais modifier une valeur de référence pour faire passer un test.
- Ces vérifications contrôlent le code, pas la validité réglementaire : la validation finale revient à une personne compétente en radioprotection.
