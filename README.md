# Skills dosimétrie

Skills pour Claude Code (et tout agent compatible Agent Skills) destinés au développement d'applications d'estimation de dose hors ligne.

| Skill | Rôle |
|---|---|
| `verif-physique` | Lance les tests de référence des calculs de dose et ne remonte que les écarts |
| `release-app` | Publie une version : tests, numéro, HTML hors ligne, contrôle, CHANGELOG, commit |
| `webapp-testing` | Teste l'application dans un navigateur Playwright (repris d'Anthropic, Apache 2.0) |

## Installation

Dans Claude Code :

```
/plugin marketplace add florentsanchez1994-crypto/skills-dosimetrie
/plugin install skills-dosimetrie@skills-dosimetrie
```

Ou copier un dossier de `skills/` dans `.claude/skills/` de votre projet.

## Avertissement

Ces skills aident à vérifier du code. Ils ne remplacent pas la validation des calculs par une personne compétente en radioprotection.

## Licences

- `verif-physique`, `release-app` : MIT (voir LICENSE).
- `webapp-testing` : Apache 2.0, © Anthropic (voir `skills/webapp-testing/LICENSE.txt`).
