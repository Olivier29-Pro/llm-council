# Changelog de LLM Council

## Provenance

Ce skill est une **dérivation successive** du framework LLM Council. Chaque maillon de la chaîne est crédité conformément aux règles d'attribution (CC BY).

| # | Auteur | Contribution | Licence / Attribution |
|---|---|---|---|
| 1 | Andrej Karpathy | Concept original : multi-modèles, peer review anonyme, chairman. Script Python. | [GitHub](https://github.com/karpathy/llm-council) — MIT |
| 2 | Ole Lehmann / tenfoldmarc | Adaptation en skill Claude : 5 personas, sub-agents natifs, un seul modèle. | Skill Claude (non publié sous licence formelle) |
| 3 | Apsodia | Version entreprise : garde-fous (opt-in, token cap, inline). Skill mono-fichier. | [Blog Apsodia](https://www.apsodia.com/blog/skill-llm-council-claude) — CC BY |
| 4 | **Olivier Lhemann** (cette repo) | Dérivation : découpe en `references/`, versioning, README, test et ajout d'un 6ème conseiller "The long time Game Thinker | [GitHub](https://github.com/Olivier29-Pro/llm-council) — MIT |

> **Note d'attribution :** ce skill est dérivé du travail de Karpathy, Lehmann/tenfoldmarc et Apsodia. Les modifications apportées sont listées dans le changelog ci-dessous.   

## Convention de versioning

| Type | Quand | Exemple |
|---|---|---|
| **MAJOR** | Changement de flow (nb d'advisors, étapes ajoutées/supprimées) | 5 → 7 advisors, suppression de la peer review |
| **MINOR** | Nouveau garde-fou, nouvelle étape, nouveau fichier reference | Ajout opt-in contexte, ajout `example.md` |
| **PATCH** | Correction de wording, ajustement de prompt, typo | Reformulation d'un advisor, règle de ton |

### Cas concrets

| Situation | Action |
|---|---|
| Tu modifies un prompt d'advisor | Bump PATCH → `1.1.1`, ligne dans CHANGELOG |
| Tu ajoutes un 6e advisor | Bump MAJOR → `2.0.0` |
| Tu re-zippes pour Cowork | Tu sais exactement quelle version tu importes |
| Tu compares deux runs | Tu peux tracer quel prompt a produit quel verdict |

---

## 2.0.0 — 2026-12-24

- Ajout 6e advisor : The Long Game Thinker (horizon 6-24 mois, effets de compounding)
- Nouvelle tension : Executor vs Long Game (now vs trajectory)
- Anonymisation : A-E → A-F
- 11 → 13 sous-agents par exécution
- Mise à jour de tous les templates (advisors, reviewer, chairman, anonymization)
- Mise en place des fichiers minimum pour un repo Github.

## 1.1.1 — 2026-12-20

- Ajout `CHANGELOG.md` + convention de versioning + provenance
- Ajout champ `version: 1.1.1` dans le frontmatter de `SKILL.md`
- Mise à jour de l'arborescence dans `README.md`   


## 1.1.0 — 2026-12-20
- Ajout garde-fou opt-in contexte (Step 1)
- Ajout filtre de coût 8 000 tokens (Step 1)
- Artifacts inline par défaut, export fichier opt-in (Step 5)
- Ajout `references/example.md`

## 1.0.0 — 2026-12-20
- Version initiale : découpe en `references/`, 5 advisors, peer review, chairman
- **Dérivé du skill mono-fichier Apsodia** (v. blog, 06 août 2026)  