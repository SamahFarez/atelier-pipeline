# Fiche individuelle — @KEYEINES

## Rôle(s)

Release & Observabilité (arrivée en cours de projet, équipe passée de 3 à 4)

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #26 | chore(team): add KEYEINES (release & observabilité) | Refs #1 |
| — | Release v1.0.0 (tag + release GitHub) | #8 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #27 | Fiche de Sameh : vérifié dans stack.yml l'API en read_only avec /tmp en tmpfs (PR #23) et les références à l'incident #24/#25 |

## Une difficulté rencontrée et comment je l'ai résolue

Ma PR #26 était bloquée par le check obligatoire « hygiene » : mon login était dans
EQUIPE.md mais pas dans .github/CODEOWNERS. En lisant le log de la CI, j'ai compris
que les deux fichiers doivent être cohérents ; @KEYEINES a été ajouté comme
co-propriétaire de /observability/ et le check est repassé au vert.

## Ce que j'ai appris d'un autre rôle

J'ai compris comment un tag déclenche la publication des images et pourquoi les
vérifications obligatoires protègent la branche principale contre les merges cassés.

## Score `./scripts/check.sh team` en fin d'atelier

```text
━━ Travail d'équipe
  ✅ EQUIPE.md rempli (≥ 3 membres, plus de placeholder)
  ✅ Les 4 rôles sont attribués dans EQUIPE.md
  ✅ Une fiche equipe/<login>.md par membre
  ✅ CODEOWNERS sans placeholder @LOGIN_
  ✅ Logins au format @login, mêmes membres dans CODEOWNERS et EQUIPE.md
  ✅ Badge CI du README pointant vers ce dépôt
  ✅ Tag v1.0.0 présent
  ✅ Chaque login de EQUIPE.md existe sur GitHub
  ✅ ≥ 4 issues fermées par une PR (Closes #…)
  ❌ main protégée (PR obligatoire)
     ↳ voir README, séquence 0 (gh api …/protection)
  ❌ Check hygiene obligatoire sur main
     ↳ contexts ["hygiene"] (puis "ci-ok") dans la protection, README 0.1
  ❌ Chaque membre a ≥ 1 PR mergée et ≥ 1 review
     ↳ gh pr list --state merged
  ❌ Aucune PR mergée sans l'approbation d'un coéquipier
     ↳ jamais de merge « bypass » ni gh pr merge --admin
  ❌ Approbations commentées (≥ 80 % avec ≥ 20 caractères)
     ↳ dites ce que vous avez vérifié et comment, pas « LGTM »

━━ Score
  team     9 / 14
```
