# AGENTS.md — Chronologia

Règles de travail pour les agents. Le modèle : `docs/modele-evenement-masque-factoide.md`, principes résumés dans `CLAUDE.md`. L'avancement et la feuille de route : `docs/etat.md`, à lire avant d'ouvrir ou de reprendre un chantier.

## Commandes

```bash
uv sync                                  # demande prosopo-gw cloné à côté (../prosopo-gw)
uv run python -m pytest -q               # toute la suite, moins de 10 s : la lancer en entier
uv run mypy                              # 0 erreur
uv run python -m chronologia --help      # les commandes ; détail de chacune dans docs/etat.md
```

## Où est quoi

- `chronologia/adapters/geneweb/` : de la `Genealogy` de prosopo-gw vers la couche Source.
- `chronologia/persistence/` : schéma SQLite, triggers, lecture et écriture.
- `chronologia/interpretation/` : moteur de rapprochement d'homonymes, sans accès à la base.
- `chronologia/services/` : import et rapprochement, chacun en une transaction.
- `chronologia/etalon/` : jeu étalon du projet Hesdin. `chronologia/ressources/` : repérage dans les inventaires d'archives.

## Ne pas casser

- **R10** : couche Source en insertion seule, tenue par des triggers. Une rétractation s'écrit dans `audit_retractation`, jamais par suppression.
- **R13** : texte d'origine gardé tel quel (`date_brute`), aucune déduplication silencieuse.
- **R18, R26** : un agent ne verse que « proposé », au degré « possible » ou « probable », jamais sans indice.
- **Étalon** : tout chemin lu ou écrit est hors du dépôt (`verifier_hors_depot`) ; mesures et messages ne contiennent que des agrégats et des codes.

## Choix de pile (retenus)

- **Langage du cœur** : Python (backend, import, rapprochement, passerelle vers les modèles de langage). Pas de réécriture : le socle et le parseur `prosopo-gw` sont en Python et testés. OCaml abandonné pour le connecteur GeneWeb (le parseur Python le remplace). Rust seulement en extension isolée (PyO3) si le profilage montre un goulot précis ; Go écarté.
- **API** : FastAPI (déjà utilisé dans prosopo-gw). Les écrans passent toujours par l'API, jamais autour (R18, R24).
- **Interface** (dossier `web/`, à créer) : SPA React + TypeScript + Vite, servie en fichiers statiques par FastAPI ou Traefik (aucun serveur Node en production). TanStack Query (appels et cache) et TanStack Table (listes de propositions), Tailwind + composants Radix (ou shadcn/ui), MapLibre GL pour les cartes. Types TypeScript générés depuis l'OpenAPI de FastAPI (`openapi-typescript`) pour éviter la dérive du contrat.
- **Ordre de développement des écrans** : validation, puis rattachements (feuille de route de `CLAUDE.md`). Une première version HTMX + Jinja de l'écran de validation reste possible pour éviter Node au début, mais serait à réécrire avec les cartes et les frises.

## Parseur GeneWeb

Source unique : dépôt `prosopo-gw` (`../prosopo-gw`), monorepo `uv` (Python ≥ 3.11) à deux membres : `core` (package `geneweb-py`, seule dépendance de Chronologia, en locale éditable `../prosopo-gw/core`) et `atelier` (`prosopo-gw-atelier`, nettoyage des lieux, export « pivot »). Toute adaptation du format GeneWeb se fait dans prosopo-gw, jamais copiée ici. prosopo-gw est public : fixtures synthétiques seulement.

- Le parseur finalise comme `gwc` (décision 21) et garde entier un complément de lieu entre crochets qui contient « - » (décision 22, test `test_complement_entre_crochets_avec_tiret_reste_entier`).
- `core` déduit aussi des organisations (`Organization`, fichier compagnon `org.json`) et des « expériences partagées » : calculs, non importés (question ouverte §9.2-6).
- L'export pivot de l'atelier (`lieux`, `niveaux_lieux`, `ecritures_lieux`) est un candidat pour les lieux historiques ; articulation ouverte (§9.2-9).
- Après une évolution de prosopo-gw : `uv sync`, puis `uv run python -m pytest -q` et `uv run mypy`.

## Garde-fous

- Bases réelles (`~/code_dev/TOLDOT/xxx_archive_GENEWEB_PROJECTS/...`) : lecture seule, jamais copiées, importées ni versionnées ici ; essais par scripts éphémères hors Git ; aucune donnée nominative dans les logs ni comptes-rendus (agrégats seulement).
- Toute décision de modèle se consigne d'abord dans le document de référence (journal, section concernée, §9). Prochaine règle : R35.
- `docs/etude-page-claude.html` est généré : `uv run --no-project --with markdown python tools/build_page.py`.
- TDD : le test d'abord. Vérifications avant de rendre : les commandes ci-dessus.
- Pas de `git add -A` ni de push sans accord explicite.
