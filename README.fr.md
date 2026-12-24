# Claude LLM Council
[English](README.md) | **Français**
![LLM Council : 6 conseillers IA autour d'une table, avec un Chairman](assets/LLM_Council_hero_table_v2.jpeg)

> Soumettez vos décisions à 6 conseillers IA en parallèle. Peer review anonyme, synthèse actionnable.

**Le LLM Council est un skill Claude qui orchestre 6 personas IA en délibération structurée — avec peer review anonymisée et synthèse finale — pour analyser une décision stratégique sous plusieurs angles avant de trancher.** Inspiré du framework open source d'Andrej Karpathy (cf. [LLM Council](https://github.com/karpathy/llm-council)), il existe aujourd'hui en plusieurs variantes, dont une version sécurisée développée par [Apsodia](https://www.apsodia.com/blog/skill-llm-council-claude) pour un usage professionnel en entreprise.

## Principe

Au lieu de faire confiance à une seule réponse IA, le skill :

1. **Scan** votre workspace (opt-in - CLAUDE.md, mémoire, contexte projet)
2. **Formule** votre question en prompt neutre
3. **Lance 6 conseillers en parallèle**, chacun avec un style de pensée distinct
4. **Anonymise** leurs réponses puis lance une **peer review croisée**
5. **Synthétise** le verdict final via le Chairman

## Installation

### Claude Cowork (desktop)

Le skill est **portable** : le même dossier fonctionne sur tous les surfaces Claude.

1. Ouvrez l'app **Claude Desktop** (macOS / Windows / Linux) → onglet **Cowork**
2. Sidebar → **Customize** → **Skills** → **+** → **Upload a skill**
3. Sélectionnez le `.zip` du dossier `llm-council/`
4. Le skill apparaît dans la liste, activé par défaut

> **Note :** Cowork ne lit pas le répertoire `~/.claude/skills/` — l'upload via l'UI est obligatoire (contrairement à Claude Code qui le lit nativement).   

### Claude Code (terminal)

```bash
# Option A : git clone
git clone https://github.com/votre-repo/llm-council ~/.claude/skills/llm-council

# Option B : copie manuelle
mkdir -p ~/.claude/skills/llm-council
cp -r . ~/.claude/skills/llm-council/
```

Redémarrez Claude Code.

### Claude.ai (web)

1. Settings → **Capabilities** → activez *Code execution*
2. Customize → **Skills** → **+ Create skill** → *Upload a skill* → sélectionnez le `.zip`
3. Activez le toggle

## Utilisation

### Prompt prêt à copier

```text
Lance le LLM Council sur cette question : {{decision}}.
Contexte : {{contexte}}.
Contraintes : {{contraintes}}.
Ce que j'attends : une analyse des 6 conseillers, leur peer review, et une synthèse actionnable du Chairman avec un plan à 72 heures.
```

> **Variables à remplir :**
> - `{{decision}}` — la question à soumettre
> - `{{contexte}}` — éléments pertinents sur votre situation, votre marché, vos contraintes
> - `{{contraintes}}` — budget, délai, ressources disponibles

### Exemples d'utilisation

**Bonnes questions pour le council :**

- *« Je lance mon offre à 97 € ou à 497 € ? »*
- *« Je pivote d'un produit self-serve vers un service managé — est-ce le bon moment ? »*
- *« Mon landing page convertit à 2 %. Que manque-t-il ? »*
- *« Je dois embaucher un senior ou deux juniors. Le council tranche. »*
- *« Mon pricing : 49 €/mois avec free tier ou 99 €/mois sans ? »*

**Mauvaises questions (le skill les détecte et vous le signale) :**

- *« Quelle est la capitale de la France ? »* → factuelle, une seule réponse
- *« Résume-moi ce PDF »* → tâche de production
- *« Écris-moi un tweet »* → création, pas une décision

> **Règle simple :** si des personnes intelligentes et bien informées pourraient sincèrement être en désaccord sur la réponse, c'est une question de council. Sinon, demandez directement.   

### Déclencheurs

Le skill s'active sur ces expressions (suivies de votre question) :

- `council this` · `run the council` · `pressure-test this`
- `stress-test this` · `war room this` · `debate this`
- FR : *« fais le council sur… »*, *« soumet ça au conseil »*

## Comment ça marche

![Les étapes du LLM Council : cadrage, 6 conseillers, peer review anonyme, verdict](assets/LLM_Council_workflow.jpeg)

```
Votre question
      │
      ▼
┌─────────────┐
│   Cadrage   │  Le skill reformule la question et pose jusqu'à 3
└──────┬──────┘  questions si un contexte clé manque
       │
       ▼
┌─────────────────────────────────────────┐
│  6 conseillers en parallèle (Sonnet)    │
│  Contrarian · First Principles ·        │
│  Expansionist · Outsider · Executor ·   │
│  Long Game Thinker ·                    │
└────────────────────┬────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────┐
│  Anonymisation + Peer review (6 agents) │
│  Chaque conseiller évalue les 5 autres  │
│  sans savoir qui a écrit quoi           │
└────────────────────┬────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────┐
│  Chairman (Opus) — Verdict final        │
│  Accord / désaccord / angles morts /    │
│  recommandation + action sous 72 h      │
└─────────────────────────────────────────┘
```

13 sous-agents, ~5 minutes, un seul modèle (Claude).   

## Les 6 conseillers

| Conseiller | Rôle |
|---|---|
| **Le Contrarian** | Cherche la faille. Suppose que vous vous trompez et construit l'argumentaire le plus solide contre votre hypothèse. |
| **Le First Principles Thinker** | Repart de zéro. Ignore le contexte immédiat et repose la question depuis ses fondements. |
| **L'Expansionist** | Cherche l'upside. Part du principe que vous n'avez pas vu toute l'amplitude de l'opportunité. |
| **L'Outsider** | Regard neuf. Ne connaît pas votre secteur — pose les questions naïves qui sont souvent les plus pertinentes. |
| **L'Executor** | Que faire lundi matin ? Ne théorise pas. Transforme la délibération en plan d'action sous 72 h. |
| **Le Long Game Thinker** | Horizon 6-24 mois. Cherche les effets de second ordre : ce qui semble neutre aujourd'hui devient coûteux (ou précieux) dans un semestre. |

## Sortie

| Artifact | Format | Usage |
|---|---|---|
| Verdict du Chairman | Inline dans la conversation | Lecture immédiate |
| Rapport visuel | `council-report-[timestamp].html` | Partage, archivage |
| Transcript complet | `council-transcript-[timestamp].md` | Audit, relecture |

> **Note Apsodia :** dans la version entreprise, les artifacts sont générés inline par défaut. L'export fichier est opt-in.

## Structure du skill

```
llm-council/
├── SKILL.md                                # Prompt principal (chargé par Claude)
├── CHANGELOG.md                            # Contient l'historique des changements autres ajustements du skill
├── README.md                               # Fichier readme par défaut en EN
├── README.fr.md                            # Ce fichier
├── assets/
    ├── LLM Council_hero table_v2.jpeg      # Image d'en-tête en version FR
    ├── LLM_Council_workflow.jpeg           # Schéma des étapes en version FR
    ├── LLM Council_hero table_v2_en.jpeg   # Image d'en-tête en version EN 
    └── LLM_Council_workflow_en.jpeg        # Schéma des étapes en version EN
└── references/
    ├── advisors.md                         # Identités + consignes des 6 conseillers
    ├── reviewer.md                         # Instructions de peer review
    ├── chairman.md                         # Structure du verdict final
    ├── anonymization.md                    # Algorithme de shuffle
    └── example.md                          # Exemple complet
```

## Contraintes & limites

- **Pour quoi** : décisions stratégiques à enjeux, trade-offs réels, questions multi-options.
- **Pas pour** : questions factuelles simples, oui/non triviaux, tâches de production.
- **Coût** : 13 appels LLM par exécution (~5 min). Le filtre de coût en tokens (version Apsodia) limite le contexte injecté.   
- **Confidentialité** : le skill lit `CLAUDE.md` et la mémoire projet pour contextualiser. Vérifiez leur contenu avant usage en contexte sensible.

## Versions

| Version | Auteur | Particularité |
|---|---|---|
| Originale | Andrej Karpathy | Multi-modèles (GPT, Gemini, Claude, Grok), script Python |
| Skill Claude | Ole Lehmann / tenfoldmarc | 5 personas sur un seul modèle, sub-agents natifs |
| Entreprise | Apsodia | Opt-in fichiers, artifacts inline, filtre de coût |   
| Entreprise - Skill Claude structuré | Olivier Lhemann ([www.olivierlhemann.fr](https://www.olivierlhemann.fr)) | Dérivation : découpe `references/`, versioning, README, exemple, test - Ajout d'un conseiller supplémentaire et d'une nouvelle tension. |
