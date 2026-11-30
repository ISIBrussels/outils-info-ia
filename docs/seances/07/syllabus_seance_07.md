# Séance 7 — Outils IA

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_07.html">Slides</a>
  <a href="taches_seance_07.html">Tâches</a>
</nav>

## Objectifs de la séance

- Expliquer en une phrase ce qu’est un **LLM**
- Utiliser **Gemini** en chat (prompt utile, vérifier une réponse)
- Utiliser **Gemini Notebook** : sources, chat ancré, artefacts
- Situer rapidement d’**autres** outils (aperçu, pas le cœur)
- Savoir que la **concurrence** existe (Claude, OpenAI / ChatGPT…)
- Distinguer **copilote** et **mode agentique** (honnête, court)

## Qu’est-ce qu’un LLM ?

Un **LLM** (*Large Language Model*) est un modèle entraîné sur beaucoup de texte.

- Il **prédit** la suite la plus probable
- Utile pour rédiger, résumer, expliquer, démarrer
- Il peut aussi **inventer** (halluciner)

On vérifie toujours les faits et les sources.

Pas de maths transformers, pas de fine-tuning dans ce cours.

## Gemini : chat et usage quotidien

**Gemini** (`gemini.google.com`) : assistant général rapide.

- Reformuler, planifier, Q/R, démarrer un brouillon
- Pièce jointe / Drive selon le compte
- Réponses **pas** ancrées seulement sur *vos* documents

Utile pour démarrer. Pas un outil « lecture seule de mon PDF ».

## Anatomie d’un bon prompt

Un prompt utile :

1. **Contexte** : qui vous êtes, pour qui, dans quel cadre
2. **Tâche** : ce que vous voulez obtenir (verbe clair)
3. **Contraintes** : longueur, format, ton, ce qu’il ne faut pas faire
4. **Entrée** : texte, données, lien vers le document si besoin

Exemple : « Résume ce protocole en 5 puces pour un oral de 2 min. Garde les unités. N’invente aucun chiffre. »

## Limites : inventer, dater, vérifier

| Risque | Réflexe |
| --- | --- |
| **Hallucination** | Demander les sources, croiser ailleurs |
| **Date / actualité** | Vérifier si l’info peut être périmée |
| **Confiance excessive** | Relire comme un brouillon, pas une vérité |
| **Copier-coller brut** | Adapter, citer, assumer le texte |

Règle : l’IA propose, **vous** validez.

## Gemini Notebook : travail sur *vos* sources

**Gemini Notebook** (ex-NotebookLM) : notebook fondé sur **vos** documents.

- Vous déposez des **sources** (PDF, Doc, notes, URL si dispo)
- Le chat répond en mode **ancré** (renvois aux sources)
- Vous pouvez produire des **artefacts** (slides, podcast, résumé)

Différence clé avec Gemini chat : ici, le cœur = *vos* fichiers, pas le web général.

## Ajouter des sources

Nouveau notebook → dépôt de sources.

Formats typiques :

- **PDF** (article, rapport, polycopié)
- **Google Doc** / notes
- **Texte** collé
- **URL** si l’interface le propose

Conseil : une source **lisible** et complète vaut mieux que dix fichiers flous.

Le notebook travaille sur ce que vous lui donnez.

## Chat ancré vs chat général

| Mode | Ancrage | Usage |
| --- | --- | --- |
| **Gemini** (chat) | Large (modèle + web / outils) | Idées, reformulation, démarrage |
| **Gemini Notebook** | **Vos** sources | Questions sur un article / un dossier |

Dans le notebook : posez des questions **précises**, demandez des **citations** / renvois.

Si la réponse n’a pas de lien clair avec vos sources : méfiance.

## Artefacts : slides générés

Depuis le notebook : génération de **diapos** à partir des sources.

- Utile pour présenter un article ou un rapport
- Point de départ : à **relire** et ajuster
- Vérifier titres, chiffres, attributions

L’artefact n’est pas une soutenance finie : c’est un accélérateur.

## Artefacts : podcast / audio overview

**Podcast** / *audio overview* : synthèse orale générée à partir des sources.

- Écoute pour réviser ou découvrir un long document
- Contrôler le fond : noms, unités, conclusions
- Selon offre / région : disponibilité variable

Même règle : produit généré → **vérification** humaine.

## Artefacts : résumé écrit

**Résumé écrit** structuré dans / depuis le notebook.

- Synthèse relisible, partageable
- Garder la structure (sections, points clés)
- Comparer au PDF source sur les passages critiques

Trois familles utiles : **slides**, **podcast / audio**, **résumé écrit**.

## Partager et inviter

Comme Drive : **Partager** le notebook.

| Rôle | Effet typique |
| --- | --- |
| **Viewer** (lecteur) | Lecture seule |
| **Editor** | Modification |

Pour une remise / relecture : **Viewer** suffit souvent (preuve stable, sans risque d’édition accidentelle).

Invitez une personne nominative (compte Google), pas seulement un lien public anonyme.

## Autres outils

Aperçu uniquement, **pas** le cœur de la séance :

| Outil | Idée |
| --- | --- |
| **AI Studio** | Playground / prototypes, plutôt développeur |
| **Tasks / automations** Gemini | Relances planifiées : **hors EEE / Belgique** pour l’instant |
| **Skills / Gems** | Instructions réutilisables (aperçu) |

On reste sur **Gemini** + **Gemini Notebook** pour l’usage courant.

## Concurrence

D’autres acteurs existent :

- **Claude** (Anthropic)
- **OpenAI / ChatGPT**
- d’autres assistants selon les comptes

Ce cours se concentre sur l’écosystème **Google** accessible aux comptes étudiants HE2B.

Pas de labo multi-fournisseurs ici : juste savoir que le paysage est plus large.

## Mode agentique : honnête

**Mode agentique** : ce n’est **pas** seulement générer du texte.

C’est **faire des actions** :

- appeler des **outils**
- ouvrir le **navigateur**, lire ou écrire des **fichiers**
- enchaîner des **étapes** vers un objectif
- avec une **autonomie partielle** (l’agent avance, vous validez)

- **Claude** est plutôt **leader** sur ce terrain
- Chez Google, pour un compte étudiant en Belgique : **faible** / peu d’équivalent fiable, ou **hors BE** (ex. Tasks)

Pour ce cours : Gemini + Gemini Notebook = **copilotes**, pas agents autonomes. On vérifie toujours.

## Usage académique responsable

Check-list :

1. Dire quand l’IA a **aidé** (selon consignes du cours / du prof)
2. **Vérifier** faits, chiffres, citations
3. Ne pas inventer de **références**
4. Respecter droits d’auteur et consignes d’évaluation
5. Préférer le notebook **ancré** pour travailler un document long
6. Relire comme si c’était **votre** texte (parce que ça l’est)

## Tâche : Créer et partager un Gemini Notebook (2 points)

Gemini Notebook fondé sur un article scientifique ≥ 10 pages, chat ancré, ≥ 1 artefact (slides / podcast / résumé), invite Viewer vers `shuraux@he2b.be`.

[Tâches évaluées](taches_seance_07.html)

## Deadline

**Deadline : la veille de la prochaine séance, 20:00**

[Tâches évaluées](taches_seance_07.html)

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_07.html">Slides</a>
  <a href="taches_seance_07.html">Tâches</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
