# Étude d'« Autonomous History Hacks » : des factoïdes extraits par la machine, et ce que leurs erreurs nous apprennent

> Document d'étude, pas une décision de modèle. Les numéros de règles, de décisions et de sections renvoient à `modele-evenement-masque-factoide.md` (v0.13.2), où sont consignés les ajouts qui en découlent (§7.7, §9.2‑10, §9.2‑11).

- **Objet étudié :** le blog [*Autonomous History Hacks*](https://williamjturkel.net/autonomous-history-hacks/) de William J. Turkel (Western University, Canada), 12 billets du 12 au 22 décembre 2026. Au centre, la série *Knowledge Graphs, Semantic Search, and Factoids* ([1](https://williamjturkel.net/autonomous-history-hacks/posts/20261220-knowledge-graphs-semantic-search-and-factoids-part-1.html), [2](https://williamjturkel.net/autonomous-history-hacks/posts/20261221-knowledge-graphs-semantic-search-and-factoids-part-2.html), [3](https://williamjturkel.net/autonomous-history-hacks/posts/20261222-knowledge-graphs-semantic-search-and-factoids-part-3.html)).
- **Méthode :** lecture intégrale des 12 billets le 22 décembre 2026, examen de 8 captures d'écran. Neuf billets de ses anciens blogs (2006-2013) ont été survolés.
- **Limites :** les billets ne renvoient à aucun code publié : on juge ce qui est montré, pas l'outil. Les affirmations extraites sont comparées à la citation affichée, sans retour aux documents d'archives.
- **Droits :** aucune licence relevée sur les pages. On reprend des idées et de courtes citations.

---

## 1. En bref

Turkel confie à un agent (Gemini 4) toute la chaîne : collecte, transcription, classement, recherche, puis extraction d'affirmations, pour deux affaires criminelles non résolues destinées à un cours.

| | Julia Wallace (Liverpool, 1931) | Hall-Mills (New Jersey, 1922) |
|---|---|---|
| Documents | 123 | 1 301 |
| Mots | 803 542 | 995 603 |
| Affirmations « vérifiées par citation » | 7 917 | 6 751 |
| Entités (et variantes de noms) | 359 (1 590) | 702 (2 738) |

Coût annoncé : moins de deux dollars par affaire pour l'extraction et les vecteurs de recherche. **Aucun taux d'erreur n'est publié** : ni sur la transcription, ni sur les affirmations, ni sur les entités. Les « zéro erreur » des billets portent sur la validité des fichiers.

L'intérêt pour Chronologia est double. L'agent a proposé de lui-même un modèle proche du factoïde du King's College (référence 01), ce qui conforte le nôtre. Et les captures montrent, sur un cas réel, ce qu'une vérification par citation laisse passer.

---

## 2. Un modèle voisin du nôtre

| Champ de l'affirmation | Équivalent Chronologia | Écart |
|---|---|---|
| `subject`, `object` | MASQUE, puis IDENT_PERSONNE | Chez Turkel, l'entité est résolue dès l'extraction : pas de masque ni d'identification révisable. Chez nous, R13 l'interdit |
| `predicate` | TYPE_EVENEMENT et ROLE, contraints par R3 | Prédicats visiblement ouverts (`DID_NOT_HESITATE_ABOUT_OBJECT`) contre liste fermée |
| `claimed_time` | `date_brute`, `date_min`, `date_max` | Équivalent ; nous séparons le texte et sa normalisation |
| `attributed_to` | `declarant_masque_id` (R7) | Équivalent. Prévu dans le document, pas encore dans le code |
| `epistemic_type` (témoignage sous serment, document officiel, presse, dossier de la défense, rumeur) | `nature` et `fiabilite` sur la SOURCE, `credibilite` sur le FACTOIDE (R6) | Leur liste mélange la nature du document et le statut de la parole ; nous les séparons. `credibilite` n'est pas encore dans le code |
| `polarity` (affirmé, nié, incertain) | **Aucun** | Voir 4.3 |
| `verbatim_quote`, `verified` | Ancrage (R19, décision 37) | Même principe, mêmes limites : voir 3 |
| `item_id`, `passage_id` | PASSAGE | Équivalent |
| Une ligne par affirmation | Un factoïde par acte (R14) | Nous gardons la co-présence |
| Versement direct dans la base | Brouillon, puis validation (R18) ou délégation mesurée (R33) | Chez Turkel, la relecture vient après, au fil des consultations |

---

## 3. Ce que la citation exacte laisse passer

La chaîne de Turkel rejette toute affirmation dont la citation ne se retrouve pas mot pour mot dans la transcription. C'est notre R19. Or, sur les **19 affirmations lisibles** dans les captures, **7 ne correspondent pas à leur propre citation** :

| Affirmation affichée | Citation | Défaut |
|---|---|---|
| Wallace `VISITED` 25 Menlove Gardens **East**, affirmé | « … on his way to and from Menlove Gardens **West** » | Mauvais lieu |
| La même, affirmée (deux entrées) | « I went to Menlove-gardens, but found that the message which I had received was wrong » | Lieu précisé au-delà du texte ; même phrase comptée deux fois |
| Wallace `DID_NOT_HESITATE_ABOUT_OBJECT` imperméable, **nié** | « He did not hesitate in [my] presence » | Double négation : sens inversé |
| Wallace `NOT_ASKED_ABOUT_OBJECT_BY` imperméable, **nié** | « Did you ask the accused if the mackintosh was his? — No » | Double négation : sens inversé |
| Close `SPOKE_WITH` Julia Wallace, affirmé | « I have **seen** Mrs. Wallace frequently… » | Relation plus forte que le texte |
| Parry `PUT_FORWARD_THEORY_OF_NAKED_ASSAILANT`, affirmé | « … **the Prosecution** put forward the theory… » | Mauvais sujet : un suspect reçoit la thèse de l'accusation |

**Conséquence visible.** La partie 2 présente comme exemple une contradiction entre quatre sources qui affirment que Wallace s'est rendu au 25 Menlove Gardens East et quatre qui le nient. Aucune des quatre citations « affirmatives » ne dit *East* : deux parlent de *West*, les deux autres sont la même phrase. La contradiction naît de l'extraction, pas des archives. Le premier billet sur l'affaire rappelle d'ailleurs que cette adresse n'existait pas.

**Un huitième cas, dans le texte.** L'exemple JSON de la partie 2 place Frances Hall sur les lieux du crime, d'après Jane Gibson, avec `verified: true`. La citation parle de Jane Gibson à la troisième personne et ne dit rien d'une présence sur les lieux. Elle est abrégée dans le billet : la suite du passage peut éclairer ce point.

**Portée.** Ces 19 affirmations sont celles que les captures montrent, pas un échantillon tiré au hasard : on n'en déduit aucun taux. Elles établissent seulement que ce type d'erreur existe et qu'il passe la vérification.

**Ce qu'il faut en retenir.** L'ancrage répond à la question « ce passage existe-t-il ? ». Il ne répond pas à « ce passage dit-il cela ? ». R19 est nécessaire, pas suffisante.

---

## 4. Ce que Chronologia peut en reprendre

### 4.1 Mesurer les liens dans l'étalon (A, code)

Les fiches de l'étalon portent des `liens` entre personnes (père, mère, conjoint), mais `etalon-mesurer` ne les compare pas (`docs/projet-hesdin/mode-operatoire.md`, « Lecture des résultats »). C'est précisément la famille d'erreurs du §3 : chaque nom est juste, la relation est fausse. À faire **avant toute délégation** (R33), sans quoi un taux d'erreur signé ignorerait ce défaut. À prévoir :

- une **liste fermée** des valeurs de `nature`, aujourd'hui en texte libre dans le schéma ;
- une comparaison du triplet `de`, `vers`, `nature`, une fois les personnes appariées par rang ;
- le traitement des liens **symétriques** (`conjoint`), où l'ordre ne compte pas ;
- un décompte distinct pour le lien **inversé** (bonnes personnes, mauvais sens) et la **mauvaise nature** ;
- les liens dont une personne est mal appariée, comptés à part pour ne pas compter deux fois la même faute.

### 4.2 Nommer le risque (A, document)

Le tableau des risques (§7.7) opposait l'ancrage aux inventions. Il lui manquait le contresens. **Consigné en v0.13.2** : « Citation exacte, affirmation fausse ». Nos parades existent déjà pour l'essentiel : types et rôles en liste fermée (R3), lecture humaine du passage affiché (R18, §7.4), étalon (R33). Il reste à mesurer les liens (4.1).

### 4.3 Dire si la source affirme ou nie (B, modèle)

Notre modèle n'a pas de polarité. Le besoin est réel dans l'état civil du XIXᵉ siècle : « père non dénommé », « a déclaré ne savoir signer », « il n'a pas été fait de contrat de mariage » (mention attendue dans les actes de mariage depuis la loi du 10 juillet 1850, citée de mémoire). L'import GeneWeb le contourne déjà par un type (`non_mariage`).

**Consigné en v0.13.2** dans la question §9.2‑10, sans décision. Points à trancher :

- **où la porter** : le factoïde entier, ou un de ses éléments (participation, qualité, relation) ;
- **ne pas y mêler le doute** : la valeur « incertain » de Turkel confond « la source nie » et « la source hésite » ;
- **jamais dans le nom du type** : un type négatif avec une polarité « nié » inverse le sens (§3) ; `non_mariage` serait à reprendre ;
- **l'effet sur les comptages** (R29) : nié par la source, absent du registre et non observé sont trois choses.

La capacité de signer relève aussi de la proposition 9 de la relecture (`relecture-oncle-neveu.md`, 3.2), non encore tranchée.

### 4.4 Des variantes de métiers proposées par la machine (B, référentiel)

Pour chercher hors ligne, Turkel fait produire en une passe un petit thésaurus (`overcoat` retrouve `mackintosh`, `waterproof`…). Le procédé convient à notre manque sur les métiers : 41 % des `#occu` sont reconnues directement, les échecs venant surtout des formes féminines et anciennes (§9.2‑11). **Consigné en v0.13.2**, avec ses conditions :

1. n'envoyer que la **liste des libellés distincts non reconnus**, sans nom de personne. Certains contiennent un lieu ou un employeur : les écarter d'abord, ou employer un modèle local (R21) ;
2. le modèle propose un terme du vocabulaire et la raison (féminin, graphie ancienne, abréviation, composé), ou répond « aucun » ;
3. un humain valide ; la forme retenue rejoint les formes rencontrées, sur le patron de FORME_LIEU (décision 30) ;
4. la couverture est **remesurée avec les mêmes hypothèses**, les variantes admises comptées à part (R29).

### 4.5 Plus tard (C)

| Idée | Billet | Usage chez nous | Quand |
|---|---|---|---|
| **Interroger la base par un modèle léger**, au moyen d'outils bornés (chercher, lire le contexte, vérifier la citation) ; un corpus obligatoire par requête, sinon refus | *Talking with the Archive* [1](https://williamjturkel.net/autonomous-history-hacks/posts/20261218-talking-with-the-archive-part-1.html), [2](https://williamjturkel.net/autonomous-history-hacks/posts/20261219-talking-with-the-archive-part-2.html) | Accès en lecture seule, par l'API ; chaque réponse renvoie au passage et dit ses hypothèses (R24, R29) | Après l'API et l'écran de validation |
| **Recherche hybride** : mots exacts et proximité de sens, classements fusionnés | [*Factoids* 1](https://williamjturkel.net/autonomous-history-hacks/posts/20261220-knowledge-graphs-semantic-search-and-factoids-part-1.html) | Recherche dans les transcriptions. **Pas pour les homonymes** : le billet note que la proximité de sens confond les noms propres voisins | Quand il y aura des transcriptions |
| **Page consultable sans serveur** : données chargées par des balises `script`, car le navigateur bloque la lecture de fichiers locaux | [*Julia Wallace* 2](https://williamjturkel.net/autonomous-history-hacks/posts/20261215-the-julia-wallace-murder-1931-part-2.html) | Dossier de travail hors ligne (§7.10, décision 47) | Avec la saisie |
| **Photos en double** repérées par empreinte visuelle, signalées et jamais supprimées | [*Julia Wallace* 1](https://williamjturkel.net/autonomous-history-hacks/posts/20261215-the-julia-wallace-murder-1931-part-1.html), [2](https://williamjturkel.net/autonomous-history-hacks/posts/20261215-the-julia-wallace-murder-1931-part-2.html) | Dépôt de photos prises en salle de lecture (R24) | Avec la saisie |
| **Collecte en deux temps** : plan à approuver, puis téléchargement ; empreintes, journal des exclusions, respect des refus des sites | *Hall-Mills* [1](https://williamjturkel.net/autonomous-history-hacks/posts/20261216-the-hall-mills-double-murder-1922-part-1.html), [2](https://williamjturkel.net/autonomous-history-hacks/posts/20261217-the-hall-mills-double-murder-1922-part-2.html) | Suite possible de `sources-reperer`, dans les conditions de chaque service d'archives | À instruire |
| **Classeur qui apprend au fil du tri** du chercheur | [Old Bailey, bilan (2008)](https://williamjturkel.net/blog/posts/20080703-naive-bayesian-in-old-bailey-part-14.html) | Calibration du barème à partir des décisions humaines (§9.2‑1) | Après la validation des propositions |

---

## 5. Ce qu'il ne faut pas reprendre

- **Le mot « vérifié »** pour une simple concordance de texte. Chez nous, un passage est lu par un humain, délégué ou importé (décision 55) ; aucun autre label ne doit suggérer davantage.
- **Des prédicats libres.** Ils multiplient les relations quasi synonymes et rendent la négation ambiguë.
- **La résolution des entités à l'extraction** (R13). Une variante mal rattachée devient invisible.
- **Le versement en masse sans mesure** (R18, R33). Le coût d'extraction est presque nul ; celui de la relecture ne l'est pas, et c'est lui qui limite le volume utile.
- **Le plus court chemin comme preuve.** L'exemple de la partie 3 relie deux personnes par `SPOKE_WITH`, tiré d'un « I have seen ». Un chemin vaut ce que vaut son maillon le plus faible.
- **Un comptage de contradictions sans dédoublonnage** : deux fois la même phrase ne font pas deux témoins.

---

## 6. Les autres billets

Trois billets ne demandent aucune suite : le billet d'ouverture (12 décembre), *Tooling Up with Omarchy* (poste de travail) et *The Art of Detection* (pédagogie). Ce dernier contient une idée utile au rôle « en formation » (décision 52) : ne livrer les documents que par étapes, pour que l'hypothèse évolue comme dans une vraie enquête.

La série est en cours : la partie 3 date du 22 décembre 2026. À relire si un taux d'erreur ou le code sont publiés.

---

## 7. État des propositions (22 décembre 2026)

| n° | Proposition | Priorité | État |
|---|---|---|---|
| 1 | Mesurer les liens dans l'étalon (4.1) | A | À faire, chantier de code séparé |
| 2 | Risque « citation exacte, affirmation fausse » (4.2) | A | Consigné, §7.7 |
| 3 | Polarité : la source affirme ou nie (4.3) | B | Versé à §9.2‑10, non tranché |
| 4 | Variantes de métiers proposées par la machine (4.4) | B | Versé à §9.2‑11, non tranché |
| 5 | Idées pour plus tard (4.5) | C | Notées ici seulement |

Aucune décision de modèle, aucune nouvelle règle d'intégrité.
