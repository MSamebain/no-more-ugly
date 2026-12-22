# No More Ugly

**Un skill product design UI et UX pour agents IA. Refuse l'interface et l'expérience produit non prouvées.**

[![Licence MIT](https://img.shields.io/badge/licence-MIT-black.svg)](LICENSE)
[![Version 3.3.1](https://img.shields.io/badge/version-3.3.1-black.svg)](CHANGELOG.md)
[![Markdown seulement](https://img.shields.io/badge/skill-Markdown%20only-black.svg)](#installation)
[![Aucun script, hook ou télémétrie](https://img.shields.io/badge/no-script%20%C2%B7%20hook%20%C2%B7%20telemetry-black.svg)](#installation)
[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

English: [README.md](README.md)

![No More Ugly — Refuse unproven product UI and UX. Un écran mobile refusé, menu latéral, icônes minuscules, anneau de chargement fantôme et toast incertain, à côté d'un écran prouvé, ligne de chargement, grand bouton Done et barre basse. Mesuré : cibles de 32 px à 48 px, contraste de 1,34:1 à 7:1, 3 touches à 1 touche](assets/no-more-ugly-hero.png)

Votre agent dit que l'écran est fini. L'est-il ? No More Ugly lui fait mesurer l'écran, refuser ce qui échoue, le réparer quand vous le demandez, et écrire ce qu'il n'a pas pu vérifier.

C'est un dossier de Markdown pur que votre agent lit. Rien ne s'exécute. Il couvre d'abord le produit mobile quotidien et la webapp installée, puis le produit desktop, les formulaires et tableaux de bord denses, et les landing pages sous la direction de votre marque.

## Voir la différence

![Gros plans du même écran fictif de commandes, avant et après une exécution. Bouton Export et sa note : contraste du texte 2,72:1 puis 5,86:1, anneau de focus 1,32:1 puis 7,46:1. État d'une commande : une pastille de couleur seule, puis la pastille avec On time ou Late, et des montants alignés. Commande refusée : le mot Error et des champs vidés, puis la raison, quoi faire, et la saisie gardée](assets/before-after-dashboard.png)

Une demande, une exécution, sur l'écran fictif d'une boulangerie avec huit défauts plantés : les huit ont disparu et les chiffres n'ont pas bougé. L'agent a aussi ajouté une règle de formulaire que personne n'avait demandée, et l'a dit. [Grille, mesures et rapport complet](docs/cases/2026-12-22-dashboard-form/README.md) (en anglais).

## Démarrage rapide

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

Puis demandez à votre agent, avec vos mots :

| Vous voulez | Dites |
|---|---|
| Savoir ce qui ne va pas | Relis l'écran app.html avec No More Ugly. Ne modifie rien. |
| Le faire réparer | Corrige cet écran avant la mise en ligne, avec No More Ugly. |
| Le faire repenser | Refais la navigation mobile de cette app avec No More Ugly. |

Les essais publiés ont utilisé des demandes en anglais.

**Lisez la réponse.** Un court résumé vient d'abord, puis un rapport dont la ligne Verdict dit PASS, REVISE ou ESCALATE. Une ligne P0 veut dire que l'écran ne sort pas ; son ID de règle ouvre une [page de règle](docs/rules/README.md) qui dit pourquoi. Not reviewed liste ce qui n'a pas été vérifié, Human retest les gestes qui vous restent. Vous n'êtes pas d'accord : [pourquoi mon écran est-il refusé ?](docs/faq.md) (en anglais)

Un autre agent, une copie manuelle ou un commit figé : [Installation](#installation).

## Ce que ça change, mesuré

Même modèle, mêmes écrans fictifs, avec et sans le skill. Trois exécutions par brief : de petits échantillons, une tendance et non un taux.

| | Sans | Avec | Source |
|---|---|---|---|
| Défauts plantés encore en échec après une refonte, trois exécutions cumulées | 6 sur 21 | **0 sur 21** | [tour 3](docs/evals/2026-12-22-claude-code-round-3/results.md) |
| Lignes modifiées sur un écran prévu déjà bon, trois exécutions cumulées | 367 | **100** | [tour 3](docs/evals/2026-12-22-claude-code-round-3/results.md), avec sa réserve : l'écran cachait un vrai défaut |
| Revues qui disent quoi retester à la main | 0 sur 18 | **18 sur 18** | [tour 2](docs/evals/2026-12-21-claude-code-round-2/results.md) |
| Revues appuyées sur des mesures navigateur | 1 sur 18 | **15 sur 18** | [tour 2](docs/evals/2026-12-21-claude-code-round-2/results.md) |

**Ce que ça ne change pas.** Pour une simple revue, le même modèle sans le skill trouve presque les mêmes défauts plantés, et le skill prend environ trois fois le temps et quatre fois le coût ([tour 2](docs/evals/2026-12-21-claude-code-round-2/results.md)). Le seuil fixé pour les évaluations, 6 briefs gagnés sur 6, n'est pas atteint : [tour 1](docs/evals/2026-12-21-claude-code/README.md), 3 gagnés, 2 nuls, 1 perdu ; tour 2, 1 gagné, 5 nuls, 0 perdu. Aucun lecteur extérieur ne l'a encore testé.

Autres preuves, défaites comprises (en anglais) : [trois revues d'un même écran, les 14 mêmes règles à chaque fois](docs/evals/2026-12-22-3-3-0/README.md), [les exceptions laissées en paix](docs/evals/2026-12-22-3-1-0/README.md), [un contrôle des refontes qui a manqué sa barre](docs/evals/2026-12-22-directions/README.md), [un cas par terrain](docs/cases/README.md), [les mots chargés](docs/load-budget.md), [chaque exécution d'agent, datée](docs/agent-trials.md), [les écarts ouverts](docs/known-gaps.md).

## Ce qu'il refuse

| Refus | Seuil |
|---|---|
| Cible tactile trop petite | sous 44 px au toucher (NMU-001) |
| Contraste texte trop faible | sous 4,5:1, clair ou sombre, mesuré (NMU-003) |
| Navigation dans la zone de l'indicateur d'accueil | toute cible que le geste système peut voler |
| Animation sur action clavier | toute |
| Animation de geste quotidien trop longue | au-delà de 300 ms sans waiver écrit (NMU-007) |
| Indicateur de focus | sous 3:1 ou invisible (NMU-037) |
| Toast émis après les appels réseau | le retour commence au geste, jamais un succès annoncé avant d'être vrai |
| Indicateur de chargement invisible | arc nul, pas de segment minimal, faux 100 % |
| Menu latéral mobile imposé | pas d'alternative une main |
| Accent sur surfaces entières | petites touches, sémantique préservée |
| État vide sans action | erreur sans réparation |
| Livraison sans rapport chiffré | pas de chiffres, pas de livraison |

Critères complets : l'[index des règles](skills/no-more-ugly/references/rejection.md), chargé à chaque route, porte chaque seuil et chaque sévérité ; une fiche par règle dans [references/cards](skills/no-more-ugly/references/cards/NMU-001.md), lue avant de citer son ID, porte source, méthode, applicabilité, exemples et test. Une page par règle, pour les lecteurs humains, avec sa source vérifiée contre le standard publié, en anglais : [docs/rules](docs/rules/README.md)

![Cibles et contraste, mesurés sur l'écran : une cible refusée de 32 px avec texte fantôme à 1,34:1 de contraste, à côté d'une cible prouvée de 48 px avec texte réel à 7:1](assets/targets-and-contrast.png)

## Quatre verbes

Quatre verbes maximum. Chacun est une phrase qu'un humain peut dire et qu'un agent sait exécuter avec la même boucle de preuve.

- **`review`** — relire un écran contre les seuils. Constats P0 bloquant, P1 majeur, P2 mineur, P3 polish, chacun avec ID de règle, mesure, seuil et correction proposée. Aucune modification sans demande.
- **`refuse`** — refaire ce qui échoue. Corriger bloquants et majeurs dans le périmètre autorisé, jamais les règles métier, puis revérifier.
- **`mobile`** — passer en produit mobile quotidien. Une main, barre basse et page Plus par défaut, zones de sécurité, touches comptées avant et après.
- **`prove`** — prouver la livraison. Checklist, chiffres, limites honnêtes, retest humain précis. Jamais prétendre un test non effectué.

![Chargement honnête et états : progression réelle à 72 pour cent avec retour au geste, état vide avec une sortie, état d'erreur avec un réessai](assets/loading-and-states.png)

Prompts à essayer : [examples/prompts.md](skills/no-more-ugly/examples/prompts.md)

## Pourquoi pas un skill design plus grand ?

Utilisez les grands pour ce qu'ils font le mieux. No More Ugly est volontairement plus étroit.

| Besoin | Mieux adapté |
|---|---|
| Inventer une direction marketing distinctive à partir de rien | Anthropic frontend-design, Taste Skill, Impeccable |
| Chercher styles, palettes et paires de polices | UI UX Pro Max |
| Verbes de direction, détecteur, hook et CI | Impeccable |
| Goût et polish d'animation | Skills d'Emil Kowalski |
| UI et UX produit quotidien, webapp mobile installée, produit desktop, formulaires et tableaux de bord denses, landing sous la direction de la marque, touches comptées, zones de sécurité, toast au geste, chargement honnête, rapport de livraison chiffré | **No More Ugly** |

La différence n'est pas plus de règles, c'est une porte de refus pour les écrans utilisés chaque jour, en Markdown pur, sans script, hook, télémétrie ni appel réseau. Les faits, licences et dates derrière ce tableau, et ce que le skill ne fait pas : [positionnement](docs/positioning.md) (en anglais).

## Installation

Le skill est en Markdown pur. Zéro script, zéro hook, zéro télémétrie, zéro réseau ; des illustrations statiques dans le README, rien ne s'exécute. Le point d'entrée se lit en quelques minutes ; les références se lisent à la demande.

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

Cette commande installe la branche par défaut du moment. Pour figer ce que vous avez relu, ajoutez son commit : `npx skills add MSamebain/no-more-ugly#<commit> --skill no-more-ugly`, puis comparez les SHA-256 des notes de version.

L'état honnête vit en un seul endroit : [docs/known-gaps.md](docs/known-gaps.md) consigne les preuves d'installation et de déclenchement, les bloquants ouverts et les waivers ; ce README ne recopie pas cet état. L'installeur est un outil tiers avec ses propres règles ; ce dépôt n'envoie rien.

- **Ce que crée la commande unique, dans un projet :** le dossier entier dans `.agents/skills/no-more-ugly/`, un lien vers lui pour chaque agent que l'installeur détecte (pour Claude Code, `.claude/skills/no-more-ugly/`), et `skills-lock.json` avec le commit installé. Agents vérifiés, avec versions et dates : [docs/agent-trials.md](docs/agent-trials.md).
- **Copie manuelle : prenez le dossier [`skills/no-more-ugly/`](skills/no-more-ugly/) de ce dépôt en entier, jamais SKILL.md seul** (ses liens pointent vers `references/`, `checklists/` et `examples/` à côté) :
  - Claude Code : `~/.claude/skills/no-more-ugly/` pour tous les projets, ou `.claude/skills/no-more-ugly/` dans un projet.
  - Codex : `~/.agents/skills/no-more-ugly/` ou `~/.codex/skills/no-more-ugly/` pour tous les projets ; `.agents/skills/no-more-ugly/` ou `.codex/skills/no-more-ugly/` dans un projet.
  - Cursor : `.agents/skills/no-more-ugly/` ou `.cursor/skills/no-more-ugly/` dans le projet, ou une règle projet pointant sur le `SKILL.md` du dossier copié.
  - Copilot, Gemini et équivalents : copier le dossier dans le répertoire skills ou instructions de l'agent ; si un seul fichier d'instructions est lu, le pointer sur le `SKILL.md` copié en gardant le dossier à côté pour que les références se résolvent.
- **Agents qui lisent un fichier AGENTS.md mais aucun dossier de skills :** après avoir installé ou copié le dossier, ajoutez ces lignes à l'AGENTS.md du projet. Non vérifié dans un essai consigné.

  ```markdown
  ## Interface work
  Before building, changing or reviewing any product screen, read `.agents/skills/no-more-ugly/SKILL.md` and follow it, with the references it routes to.
  ```
- **Tout autre agent :** le pointer sur [SKILL.md](skills/no-more-ugly/SKILL.md) avant tout travail d'interface. Références à la demande.
- **Sans agent :** utiliser [checklists/review.md](skills/no-more-ugly/checklists/review.md) comme grille de revue humaine.

Version actuelle : 3.3.1, voir [CHANGELOG.md](CHANGELOG.md) et les [notes de version v3.3.1](docs/releases/v3.3.1.md), avec le passage au rapport v3 dans les [notes v3.0.0](docs/releases/v3.0.0.md). Une release GitHub taguée est une action mainteneur en attente, listée dans [docs/known-gaps.md](docs/known-gaps.md) ; en attendant, épinglez le commit exact que vous avez relu plutôt qu'une branche qui bouge.

Vérification de confiance : le skill est en Markdown seulement ; le dépôt ajoute ces illustrations du README et deux fichiers de données que rien n'exécute, la configuration des issues GitHub et [CITATION.cff](CITATION.cff). Signaler une faille : [SECURITY.md](SECURITY.md). Lisez le point d'entrée d'abord, les références à la demande. Aucun script d'installation ne tourne, aucun hook n'est enregistré, aucune télémétrie n'est envoyée, aucun appel réseau n'est fait par le skill lui-même.

### Dépannage d'installation

- **L'agent ne déclenche pas le skill.** Nommez-le, « avec No More Ugly », et pointez une fois sur le `SKILL.md` copié. Vérifiez que le dossier s'appelle exactement `no-more-ugly` et que le `name` du frontmatter correspond.
- **Installé, mais l'agent ne liste pas le skill.** La commande unique a mis le dossier dans `.agents/skills/` et votre agent lit un autre dossier : copiez ou liez le dossier entier vers le chemin de cet agent ci-dessus. Dans Codex, le skill peut aussi être nommé `$no-more-ugly`.
- **Les liens de références ne se résolvent pas.** SKILL.md a été copié seul. Copiez le dossier entier ; références, checklists et exemples voyagent à côté.
- **La commande unique dit « No valid skills found ».** Le frontmatter ne se lit pas : vérifiez que la ligne `description` de `SKILL.md` est entre guillemets. Sinon, revenez à la copie manuelle ci-dessus et rapportez l'erreur exacte en issue.
- **L'agent charge tout et dilue les seuils.** Il a ignoré le routeur : redites « route d'abord, trois références maximum, énonce la route ».
- **Constats sans mesures.** Refusez le rapport : triple preuve, ID de règle, preuve, correction, ou hypothèse étiquetée. Pas de chiffres, pas de livraison.

## Ce que No More Ugly n'est pas

- Ni bibliothèque de composants, ni générateur de styles, ni machine à palettes.
- Ni détecteur, hook, CLI ou extension. Rien ne s'exécute.
- Ni générateur d'identité de marque. Landing et surfaces de marque sont couvertes sous la direction de la marque, labo d'abord, affirmations prouvées ; inventer un territoire à partir de rien relève des skills de direction.
- Ni remplaçant d'un designer ou d'un vrai téléphone. Il exige le retest humain et dit ce qui n'a pas été vérifié.
- Il ne touche jamais aux règles métier du projet hôte.

## La boucle de preuve

Une demande va vers un verbe et trois références au maximum. L'agent note l'état de départ, travaille, remesure sur le même état, et signale tout ce qu'il a aggravé. Chaque constat porte un ID de règle, un endroit et une mesure, sinon il s'appelle hypothèse. Une décision manquante est une question, jamais une invention. Déjà bon est un verdict valide : pas de refonte pour la refonte.

![Refusé, avec des chiffres : un rapport de revue d'écran listant P0 NMU-001 cible de 32 px contre un seuil de 44 px, P0 NMU-003 contraste de 1,34:1 contre 4,5:1, P1 NMU-016 trois touches comptées à une, et Not reviewed écrit](assets/report-with-numbers.png)

Le rapport, champ par champ : [spécification](docs/report-spec.md) (en anglais). Checklists : [livraison](skills/no-more-ugly/checklists/delivery.md) · [revue](skills/no-more-ugly/checklists/review.md). Tests à copier dans votre projet : [tests/README.md](skills/no-more-ugly/tests/README.md).

## Exemples et références

<details>
<summary>Huit exemples détaillés : cas anonymisés, rapports types, une revue fictive</summary>

- [Le toast invisible](skills/no-more-ugly/examples/before-after/01-toast.md) — retour émis après les appels réseau, perçu comme rien, puis immédiat, perceptible, réglé à l'œil.
- [Le menu mobile incliquable](skills/no-more-ugly/examples/before-after/02-mobile-nav.md) — menu latéral, voile interceptant, boutons dans la zone de l'indicateur d'accueil, puis barre basse, touches comptées, vraies zones de sécurité.
- [L'anneau fantôme](skills/no-more-ugly/examples/before-after/03-loading-line.md) — anneau pâle de 20 px à 0 %, contraste 1,34:1, puis ligne sous le header, rampe plafonnée, réel dominant.
- [Classer les modules A, B, C](skills/no-more-ugly/examples/mobile-classification.md) — pleinement mobile, consultation dégradée, ou desktop assumé, décidé par écrit avant de coder.
- [Le registre vivant des écarts](skills/no-more-ugly/examples/gap-register.md) — écarts connus en un seul endroit, sévérité, correctif retenu, exceptions bornées, historique avec commits.
- [Rapport prove : navigation mobile](skills/no-more-ugly/examples/prove-mobile-navigation.md) — un `prove` complet sur un vrai écran : classification A, B, C, touches de référence, porte de refus, correction, après compté, registre des écarts, retest humain précis.
- [Audit localisé, IDs de règles](skills/no-more-ugly/examples/audit-file-line.md) — un rapport v3 : verdict d'abord, constats un par ligne, `fichier:ligne — NMU-000 — P0 à P3 — preuve — correction`, triple preuve, Not reviewed écrit.
- [Test de revue sur app fictive](skills/no-more-ugly/examples/review-fictional-app.md) — grille scellée avant revue, 11 défauts plantés sur 11 trouvés, 2 cibles non plantées manquées puis rattrapées au recontrôle, 0 faux positif, pièges gardés en hypothèses, biais écrit ; son empreinte de scellé a été gardée hors du dépôt, on ne peut donc pas la vérifier depuis le dépôt.

</details>

<details>
<summary>Ce que lit l'agent, par sujet</summary>

- [Rejet](skills/no-more-ugly/references/rejection.md) — index des règles avec seuils et sévérités, règles d'application, registre des écarts, dérogations ; une [fiche](skills/no-more-ugly/references/cards/NMU-001.md) par règle, lue avant de la citer
- [Pages de règles](docs/rules/README.md) — une page par règle pour les lecteurs humains, non chargée par le skill : source vérifiée, raison, cas fictifs, exceptions, test, historique ; en anglais
- [Mobile](skills/no-more-ugly/references/mobile.md) — classification A, B, C, primitives canoniques, navigation, zones de sécurité, touches comptées, budgets mesurés, manifeste et mise à jour de la webapp installée
- [Animation](skills/no-more-ugly/references/animation.md) — fréquence, durées, origines, toast, interruption
- [Couleur](skills/no-more-ugly/references/color.md) — petites touches, contraste, clair et sombre
- [Chargement](skills/no-more-ugly/references/loading.md) — réel dominant, rampe plafonnée, progression honnête
- [États](skills/no-more-ugly/references/states.md) — vide, erreur, extrêmes, robustesse
- [Desktop](skills/no-more-ugly/references/desktop.md) — densité, clavier d'abord, panneaux, sélection, alternatives au glisser-déposer, zéro régression mobile
- [Formulaires et tableaux de bord denses](skills/no-more-ugly/references/forms-dashboards.md) — étiquettes, erreurs réparables, saisie naturelle confirmée, tableaux, chiffres avec période et source
- [Landing et marque](skills/no-more-ugly/references/landing-brand.md) — la marque tranche, labo d'abord, preuve du héros, mouvement qui respire, aucun dark pattern
- [Contexte design](skills/no-more-ugly/references/design-context.md) — template léger de contexte produit et design depuis votre propre produit, limites connues, leçons des corrections
- [Archétypes produit](skills/no-more-ugly/references/product-archetypes.md) — treize archétypes courts, risques dominants, états obligatoires, seuils à prouver

</details>

## D'où ça vient

Né le 2026-12-18, après une journée entière à livrer une vraie interface produit avec une IA : une figure rejetée, un toast invisible, un menu mobile incliquable, un anneau de chargement fantôme. L'humain est repassé au moins quatre fois derrière l'agent, et chaque refus a produit un meilleur écran. Chaque échec réel devient désormais un seuil, un test ou une ligne au [registre](docs/known-gaps.md).

Par Mathieu Delahousse, directeur créatif à Bordeaux. La suite : [feuille de route](docs/roadmap.md) (en anglais).

## Contribuer

Proposer un critère de rejet avec preuve : cas réel anonymisé, mesure, seuil, avant et après, test si possible. Des données, pas une opinion. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Comment changent les règles : [gouvernance](docs/governance.md) (en anglais).

## Crédits et licence

Esprit open source : apprendre des meilleurs, les créditer, améliorer sur un terrain étroit et vécu. Inspirations et licences dans [CREDITS.md](CREDITS.md). Aucun code, texte, capture ou vocabulaire de commandes copié. Principes synthétisés, exemples originaux et anonymisés. Les seuils sont choisis et assumés par ce skill ; quand une norme publique fixe le chiffre, elle est nommée dans CREDITS.md.

Licence MIT. Voir [LICENSE](LICENSE).

<small>Crédit : Ergot Studio.</small>

Mots-clés : UI, UX, product design, UX mobile, webapp installée, produit desktop, formulaires, tableaux de bord, landing pages, surfaces de marque, accessibilité, revue design, agents IA.

Comptes : 10 règles, 4 verbes, 13 archétypes, 45 IDs de règles, 45 fiches, 45 pages de règles, version 3.3.1.
