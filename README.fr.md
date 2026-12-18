# No More Ugly

**Un skill product design UI et UX pour agents IA. Refuse l'interface et l'expérience produit non prouvées.**

[![Licence MIT](https://img.shields.io/badge/licence-MIT-black.svg)](LICENSE)
[![Version 1.1.1](https://img.shields.io/badge/version-1.1.1-black.svg)](CHANGELOG.md)
[![Markdown seulement](https://img.shields.io/badge/skill-Markdown%20only-black.svg)](#installation)
[![Aucun script, hook ou télémétrie](https://img.shields.io/badge/no-script%20%C2%B7%20hook%20%C2%B7%20telemetry-black.svg)](#installation)

![Avant et après : menu latéral mobile imposé, anneau de chargement fantôme et toast invisible à gauche ; barre de navigation basse, ligne de chargement sous le header et toast immédiat à droite](assets/no-more-ugly-before-after.svg)

No More Ugly est un petit skill tranchant pour les agents IA qui construisent ou modifient des interfaces produit. Il leur apprend à refuser les interfaces et expériences qui ne peuvent pas se prouver : seuils mesurés, touches comptées, navigation, états, chargement honnête, animation, accessibilité, rapport de livraison chiffré.

Né le 2026-12-18, après une journée entière à livrer une vraie interface produit avec une IA : une figure rejetée, un toast invisible, un menu mobile incliquable, un anneau de chargement fantôme. Chaque refus a produit un meilleur écran. Ce skill transforme ces refus en méthode.

Les skills de design conseillent bien. Le conseil n'est pas la livraison : l'humain finit toujours par repasser derrière l'agent. Les autres skills aident à concevoir ; No More Ugly refuse de livrer tant que ce n'est pas prouvé. Les leçons payées deviennent des règles : chaque échec réel devient un seuil écrit, un test, ou une ligne au registre.

Par Mathieu Delahousse, directeur créatif à Bordeaux.

English: [README.md](README.md)

Mots-clés : UI, UX, product design, UX mobile, webapp installée, accessibilité, revue design, agents IA.

> **Essayez en 30 secondes, sans installation :** pointez votre agent sur [SKILL.md](SKILL.md) et dites : « Relis cet écran avec No More Ugly. Compte les touches, mesure les cibles et les contrastes, classe bloquant, majeur, polish, et ne modifie rien. »

**Installation en une commande :**

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

Vous préférez lire avant d'installer ? Copiez le dossier manuellement, ou partez de [SKILL.md](SKILL.md). Options complètes dans [Installation](#installation).

## L'ennemi

L'interface produit moyenne livrée sans preuve. Fonctionnelle mais fatigante. Pensée desktop, compressée sur mobile. Décorée avant d'être juste. Animée là où elle devrait être instantanée, invisible là où elle devrait se sentir. Indicateurs de chargement qui ne montrent rien. Navigation qui demande deux mains et une prière.

No More Ugly ne promet pas le beau. Il promet le refus : sous le seuil, l'écran est refait, pas décoré.

## Ce qu'il refuse

| Refus | Seuil |
|---|---|
| Cible tactile trop petite | sous 44 px |
| Contraste texte trop faible | sous 4,5:1, clair ou sombre, mesuré |
| Navigation dans la zone de l'indicateur d'accueil | toute cible que le geste système peut voler |
| Animation sur action clavier | toute |
| Animation de geste quotidien trop longue | plus de 300 ms, exception non documentée |
| Toast émis après les appels réseau | le retour commence au geste |
| Indicateur de chargement invisible | arc nul, pas de segment minimal, faux 100 % |
| Menu latéral mobile imposé | pas d'alternative une main |
| Accent sur surfaces entières | petites touches, sémantique préservée |
| État vide sans action | erreur sans réparation |
| Livraison sans rapport chiffré | pas de chiffres, pas de livraison |

Critères complets : [references/rejection.md](references/rejection.md)

## Quatre verbes

Quatre verbes maximum. Chacun est une phrase qu'un humain peut dire et qu'un agent sait exécuter avec la même boucle de preuve.

- **`review`** — relire un écran contre les seuils. Constats bloquant, majeur, polish, chacun avec mesure, seuil et correction proposée. Aucune modification sans demande.
- **`refuse`** — refaire ce qui échoue. Corriger bloquants et majeurs dans le périmètre autorisé, jamais les règles métier, puis revérifier.
- **`mobile`** — passer en produit mobile quotidien. Une main, barre basse et page Plus par défaut, zones de sécurité, touches comptées avant et après.
- **`prove`** — prouver la livraison. Checklist, chiffres, limites honnêtes, retest humain précis. Jamais prétendre un test non effectué.

Prompts à essayer : [examples/prompts.md](examples/prompts.md)

## Avant et après

Trois cas réels anonymisés, même écran, même brief, chiffres avant et après :

1. [Le toast invisible](examples/before-after/01-toast.md)
2. [Le menu mobile incliquable](examples/before-after/02-mobile-nav.md)
3. [L'anneau fantôme](examples/before-after/03-loading-line.md)
4. [Classer les modules A, B, C](examples/mobile-classification.md) — pleinement mobile, consultation dégradée, ou desktop assumé, décidé par écrit avant de coder.
5. [Le registre vivant des écarts](examples/gap-register.md) — écarts connus en un seul endroit, sévérité, correctif retenu, exceptions bornées, historique avec commits.
6. [Rapport prove : navigation mobile](examples/prove-mobile-navigation.md) — un `prove` complet sur un vrai écran : classification A, B, C, touches de référence, porte de refus, correction, après compté, registre des écarts, retest humain précis.

## Pourquoi pas un skill design plus grand ?

Utilisez les grands pour ce qu'ils font le mieux. No More Ugly est volontairement plus étroit : produit quotidien, UI et UX, mobile et webapp installée, touches comptées, zones de sécurité, toast au geste, chargement honnête, rapport de livraison chiffré. La différence n'est pas plus de règles, c'est une porte de refus pour les écrans utilisés chaque jour.

## Installation

Le skill est en Markdown pur. Zéro script, zéro hook, zéro télémétrie, zéro réseau ; une seule illustration dans le README, rien ne s'exécute. Une copie lisible en dix minutes.

```bash
npx skills add MSamebain/no-more-ugly --skill no-more-ugly
```

- **Copie manuelle, Claude Code, Codex, Cursor, Copilot, Gemini et équivalents :** copier ce dossier dans le répertoire skills de l'agent, ou copier [SKILL.md](SKILL.md) là où l'agent lit ses instructions projet, avec `references/` et `checklists/` à côté.
- **Tout autre agent :** le pointer sur [SKILL.md](SKILL.md) avant tout travail d'interface.
- **Sans agent :** utiliser [checklists/review.md](checklists/review.md) comme grille de revue humaine.

Épinglez une version. Voir [CHANGELOG.md](CHANGELOG.md) et les [notes de version v1.0.0](docs/releases/v1.0.0.md). Version actuelle : 1.1.1.

## Ce que No More Ugly n'est pas

- Ni bibliothèque de composants, ni générateur de styles, ni machine à palettes.
- Ni détecteur, hook, CLI ou extension. Rien ne s'exécute.
- Ni landing page ni surface de marque. Le centre est l'interface et l'expérience produit quotidiennes, UI et UX, mobile et webapp installée.
- Ni remplaçant d'un designer ou d'un vrai téléphone. Il exige le retest humain et dit ce qui n'a pas été vérifié.
- Il ne touche jamais aux règles métier du projet hôte.

## La boucle de preuve

Chaque livraison rapporte : règles appliquées avec chiffres, écarts trouvés et corrigés, exceptions assumées avec raison, limites honnêtes, retest humain en gestes précis. Une case non vérifiable est marquée non vérifiée, jamais cochée par optimisme.

La boucle est forcée, pas suggérée : modules classés A, B ou C avant de coder, baseline enregistrée et jamais aggravée, typecheck, tests et lint comparés à cette baseline, refus testé autant que le succès, budgets mesurés sur la preview déployée, écarts connus dans un registre vivant unique. Une décision manquante est un STOP plus une question, jamais une invention. Une direction ouverte se montre en propositions à comparer avant toute correction.

Checklists : [livraison](checklists/delivery.md) · [revue](checklists/review.md)

Tests à copier dans votre projet : [tests/README.md](tests/README.md)

## Références

- [Rejet](references/rejection.md)
- [Mobile](references/mobile.md)
- [Animation](references/animation.md)
- [Couleur](references/color.md)
- [Chargement](references/loading.md)
- [États](references/states.md)

## Contribuer

Proposer un critère de rejet avec preuve : cas réel anonymisé, mesure, seuil, avant et après, test si possible. Des données, pas une opinion. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Crédits et licence

Esprit open source : apprendre des meilleurs, les créditer, améliorer sur un terrain étroit et vécu. Inspirations et licences dans [CREDITS.md](CREDITS.md). Aucun code, texte, capture ou vocabulaire de commandes copié.

Licence MIT. Voir [LICENSE](LICENSE).

<small>Crédit : Ergot Studio.</small>
