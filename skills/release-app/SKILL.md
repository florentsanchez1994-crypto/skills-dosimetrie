---
name: release-app
description: Publier une nouvelle version d'une application web hors ligne (fichier HTML unique) : tests, numéro de version, assemblage, test d'ouverture, journal des changements, commit.
---

# Publication d'une version d'application hors ligne

## Procédure
1. **Version** : lire la dernière version publiée (tag git, `CHANGELOG.md` ou nom du fichier livré). Nouvelle fonction : +0.1 ; correction seule : +0.0.1.
2. **Tests** : appliquer le skill `verif-physique` (ou la suite de tests du projet). Si un écart nouveau existe, arrêter et le signaler. Ne jamais publier avec un test en échec.
3. **Numéro** : le reporter dans le `<title>` et l'écran « À propos » de l'application.
4. **Assemblage** : produire le fichier HTML unique hors ligne (scripts et styles intégrés, aucune ressource réseau) avec le script de build du projet. Ne pas écraser les versions précédentes.
5. **Contrôle hors ligne** : skill `webapp-testing`, ouverture en `file://`, console sans erreur, un calcul simple dont le résultat est connu.
6. **Journal** : ajouter en tête de `CHANGELOG.md` une entrée courte : date, version, ajouts, corrections, écarts connus.
7. **Commit** : `vX.Y : résumé`. Ne pas pousser ni créer de tag sans l'accord du mainteneur.

## Économie de tokens
- Lire seulement les fichiers modifiés depuis la version précédente (`git diff`), pas tout le code.
- Résumer la publication en 3 lignes maximum.
