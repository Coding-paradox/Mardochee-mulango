# Guide : crée ton application sans savoir coder, avec Claude

Un guide offert par la page **Avancées Technologiques** (@avanceestechnologiques), par Mardochée Mulango, MARILTECH.

Tu as commenté **APP** ? Voici la méthode complète pour créer ta propre application (boutique, école, église, restaurant...) en décrivant simplement ce que tu veux à **Claude**, l'IA d'Anthropic. Aucune ligne de code à écrire toi-même.

---

## Sommaire

1. [Ce qu'il te faut](#1-ce-quil-te-faut)
2. [Étape 1 : ouvre Claude](#étape-1--ouvre-claude)
3. [Étape 2 : décris ton idée](#étape-2--décris-ton-idée)
4. [Étape 3 : laisse Claude écrire le code](#étape-3--laisse-claude-écrire-le-code)
5. [Étape 4 : modifie avec tes mots](#étape-4--modifie-avec-tes-mots)
6. [Étape 5 : publie et partage le lien](#étape-5--publie-et-partage-le-lien)
7. [10 idées d'applis prêtes à copier](#10-idées-dapplis-prêtes-à-copier)
8. [Les limites à connaître](#les-limites-à-connaître)
9. [Aller plus loin](#aller-plus-loin)

---

## 1. Ce qu'il te faut

- Un compte **Claude** : va sur **claude.ai** ou installe l'application Claude (Android, iPhone, ordinateur).
- Une **idée claire** : à quoi sert ton appli, et qui va l'utiliser.
- 10 minutes.

Astuce : c'est plus confortable sur ordinateur, mais ça marche aussi sur téléphone.

---

## Étape 1 : ouvre Claude

Ouvre **claude.ai** (ou l'application) et commence une **nouvelle conversation**.

---

## Étape 2 : décris ton idée

Plus ta description est précise, meilleure sera ton appli. Utilise ce modèle :

```
Crée-moi une application web simple pour [ton activité].
Elle doit permettre de :
- [fonction 1]
- [fonction 2]
- [fonction 3]
Style : moderne, couleurs [tes couleurs], adaptée au téléphone.
Langue : français. Monnaie : [FC / USD / ...].
```

**L'exemple de la vidéo (boutique) :**

```
Crée-moi une application web simple pour gérer les commandes de ma boutique.
Elle doit permettre de :
- ajouter une commande (nom du client, article, prix)
- voir la liste des commandes du jour
- afficher le nombre de clients et le total du jour
Style : moderne, couleurs vert et blanc, adaptée au téléphone.
Langue : français. Monnaie : francs congolais (FC).
```

---

## Étape 3 : laisse Claude écrire le code

Claude écrit le code et affiche **l'aperçu de ton appli** directement à côté de la conversation. Tu peux déjà cliquer, ajouter une commande, tester.

Si l'aperçu ne s'affiche pas, écris simplement :

```
Montre-moi l'aperçu de l'application.
```

---

## Étape 4 : modifie avec tes mots

Tu n'aimes pas quelque chose ? Dis-le comme à une personne. Exemples :

```
Ajoute un bouton pour commander sur WhatsApp vers le numéro +243XXXXXXXXX.
```

```
Mets le total du jour en très gros, en haut de l'écran.
```

```
Ajoute une recherche par nom de client.
```

```
Ajoute mon logo en haut et change le titre en "Boutique Grâce".
```

Le bouton WhatsApp utilise un lien de type `https://wa.me/243XXXXXXXXX` : quand le client appuie dessus, WhatsApp s'ouvre avec ton numéro.

---

## Étape 5 : publie et partage le lien

Quand ton appli te plaît :

1. Utilise le bouton **Publier** ou **Partager** de Claude pour obtenir un **lien**.
2. Envoie ce lien à tes clients sur WhatsApp, Facebook, ou en affiche avec un QR code.

Pour créer un QR code de ton lien :

```
Crée-moi un QR code pour ce lien : [ton lien]
```

---

## 10 idées d'applis prêtes à copier

1. **Boutique** : catalogue de produits + bouton « Commander sur WhatsApp ».
2. **Restaurant** : menu du jour avec photos, prix et commande WhatsApp.
3. **École** : calcul des moyennes et bulletin d'un élève.
4. **Église** : programme des cultes, annonces et formulaire de prière.
5. **Salon de coiffure** : liste des coiffures, prix et prise de rendez-vous.
6. **Tontine / likelemba** : suivi des cotisations de chaque membre.
7. **Dépôt de boissons** : suivi du stock et alerte quand un produit est presque fini.
8. **Taxi / moto** : calcul du prix d'une course selon la distance.
9. **Événement / mariage** : invitation en ligne avec confirmation de présence.
10. **Révisions** : quiz pour préparer un examen (Exetat, concours...).

Pour chacune, reprends le modèle de l'étape 2 et remplace l'activité et les fonctions.

---

## Les limites à connaître

Soyons honnêtes pour que tu ne sois pas surpris :

- **Les données** : une appli simple peut garder les informations seulement sur le téléphone qui l'utilise. Si plusieurs personnes doivent voir les **mêmes** commandes en temps réel, il faut une base de données (voir « Aller plus loin »).
- **Paiements** : pour encaisser de l'argent (Mobile Money, carte), il faut un service de paiement spécialisé. Le bouton WhatsApp reste la solution la plus simple pour démarrer.
- **Vérifie toujours** : teste ton appli avant de la partager, surtout les calculs (totaux, moyennes).
- **Pas de données sensibles** : ne mets pas de mots de passe, numéros de carte ou informations privées de tes clients dans une appli de test.

---

## Aller plus loin

Quand ton appli marche et que tu veux en faire un vrai produit :

- **Claude Code** : Claude travaille directement dans un dossier de ton ordinateur pour créer des applis plus complètes.
- **Base de données** (par exemple Supabase) : pour partager les données entre plusieurs utilisateurs.
- **Hébergement** (par exemple Vercel ou Netlify) : pour mettre ton appli en ligne avec ton propre nom de domaine.

Tu peux demander à Claude de te guider :

```
Je veux transformer mon appli en vrai site avec une base de données partagée et mon propre nom de domaine. Explique-moi les étapes, simplement.
```

---

**Ce guide t'a aidé ?** Abonne-toi à **Avancées Technologiques** sur Facebook pour plus de guides IA et tech chaque semaine, et partage ce lien à un ami entrepreneur.
