# Guide : trouver des clients avec Sellbird, l'agent IA de prospection

Un guide offert par la page **Avancées Technologiques** (@avanceestechnologiques), par Mardochée Mulango, MARILTECH.

Tu as commenté **CLIENT** sous notre vidéo ? Voici tout ce qu'il faut savoir sur **Sellbird**, un agent d'IA open source qui cherche des entreprises, trouve les bonnes personnes à contacter, écrit des emails personnalisés et gère les réponses, en utilisant l'abonnement Claude ou ChatGPT que tu as déjà.

**Le projet officiel :** https://github.com/ethanplusai/sellbird

---

## Sommaire

1. [Sellbird, c'est quoi ?](#1-sellbird-cest-quoi-)
2. [Comment il travaille, étape par étape](#2-comment-il-travaille-étape-par-étape)
3. [Ce qu'il te faut](#3-ce-quil-te-faut)
4. [L'installer](#4-linstaller)
5. [Checklist : prospecter sans finir en spam](#5-checklist--prospecter-sans-finir-en-spam)
6. [Combien ça coûte](#6-combien-ça-coûte)
7. [Les règles à respecter](#7-les-règles-à-respecter)

---

## 1. Sellbird, c'est quoi ?

- Un **agent commercial IA open source** (licence AGPL-3.0), créé par le développeur ethanplusai.
- Il fonctionne avec **Claude Code** (abonnement Claude Pro ou Max) ou **Codex** (abonnement ChatGPT éligible). Pas besoin de clé API payée au token.
- Le code normal fait le travail répétitif ; l'IA sert seulement à **écrire** les emails et les réponses. C'est ce qui garde les coûts bas.
- Une version hébergée existe sur sellbird.ai (accès anticipé).

---

## 2. Comment il travaille, étape par étape

1. **Il trouve des entreprises** près de chez toi ou dans ta ville (restaurant, boulangerie, garage, coiffure...).
2. **Il analyse leur site web** pour comprendre leur activité.
3. **Il identifie le décideur** (gérant, propriétaire).
4. **Il vérifie l'adresse email** avant d'écrire.
5. **Il rédige un email personnalisé** pour chaque entreprise.
6. **Il fait des vérifications automatiques** avant l'envoi.
7. **Tu valides** : par défaut, chaque brouillon attend ton accord (mode approbation).
8. **Il envoie** depuis ta propre boîte email et **prépare les réponses** quand un prospect répond.

---

## 3. Ce qu'il te faut

- Un ordinateur (Windows, Mac ou Linux).
- Un abonnement **Claude Pro ou Max** avec **Claude Code** installé et connecté, ou un abonnement **ChatGPT** avec **Codex**.
- Une **boîte email professionnelle** pour envoyer (par exemple Google Workspace).
- **Python** installé.
- Un peu de temps pour **décrire ton activité** à Sellbird (ce que tu vends, à qui).

---

## 4. L'installer

La méthode la plus simple, montrée dans notre vidéo :

1. Ouvre **Claude Code** dans un dossier vide.
2. Donne-lui le lien du projet et demande-lui :
   ```
   Lis le README de https://github.com/ethanplusai/sellbird et installe Sellbird pour moi.
   ```
3. Claude Code vérifie Python, ta connexion Claude, configure la boîte d'envoi, puis lance l'apprentissage sur ton site.
4. Donne-lui l'adresse de **ton site** pour qu'il comprenne ton offre.

Pour les commandes exactes et à jour, suis toujours le **README officiel** du projet : https://github.com/ethanplusai/sellbird

---

## 5. Checklist : prospecter sans finir en spam

Avant d'envoyer ta première campagne, coche chaque point :

- [ ] **Boîte email dédiée** : n'utilise pas ton email principal. Crée une adresse ou un domaine réservé à la prospection.
- [ ] **Domaine configuré** : SPF, DKIM et DMARC activés chez ton hébergeur email (ton fournisseur t'explique comment).
- [ ] **Démarrage doux** : commence par 10 à 20 emails par jour, puis augmente petit à petit.
- [ ] **Mode approbation activé** : relis chaque email avant l'envoi, au moins au début.
- [ ] **Emails vérifiés** : n'écris qu'aux adresses validées, jamais à des listes achetées.
- [ ] **Message court et utile** : 3 à 5 phrases, une seule question à la fin, pas de pièce jointe au premier email.
- [ ] **Vraiment personnalisé** : cite un détail réel de l'entreprise (son site, son activité, sa ville).
- [ ] **Pas de mots qui sentent le spam** : « gratuit !!! », « urgent », majuscules partout.
- [ ] **Lien de désinscription** ou phrase claire : « Répondez STOP si vous ne souhaitez plus être contacté. »
- [ ] **Coordonnées réelles** : ton nom, ton entreprise et ton contact en signature.
- [ ] **Suivi des réponses** : réponds vite à ceux qui sont intéressés, retire immédiatement ceux qui disent non.

---

## 6. Combien ça coûte

Estimations publiées par le projet (non vérifiées par nous) :

- Recherche d'entreprises : **0 $** avec OpenStreetMap.
- Analyse des sites : **0 $** de frais d'IA.
- Écriture et envoi : ton abonnement IA existant + une boîte email (environ **7 $/mois** pour Google Workspace).
- À comparer avec les outils de prospection classiques : **250 à 500 $/mois**.

---

## 7. Les règles à respecter

La prospection par email est encadrée par la loi dans beaucoup de pays (par exemple le RGPD en Europe). Avant de prospecter :

- contacte des **entreprises**, avec un message en lien avec **leur activité** ;
- présente-toi clairement et dis **pourquoi** tu les contactes ;
- respecte immédiatement toute demande d'arrêt ;
- renseigne-toi sur les règles de **ton pays** et du pays de tes prospects.

Un outil puissant mal utilisé peut faire bloquer ta boîte email. Utilisé correctement, il peut t'apporter de vrais clients.

---

## Sources

- Dépôt officiel : https://github.com/ethanplusai/sellbird
- [AlphaSignal : Open-Source Sellbird Runs AI Sales Outreach on a $7 Subscription](https://alphasignal.ai/news/open-source-sellbird-runs-ai-sales-outreach-on-a-7-subscription)

---

**Ce guide t'a aidé ?** Abonne-toi à **Avancées Technologiques** sur Facebook pour plus de guides IA et tech chaque semaine, et partage ce lien à un ami entrepreneur.
