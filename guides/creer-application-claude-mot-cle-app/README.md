# 🚀 APP — Créer une application avec Claude, étape par étape

**Guide gratuit — Avancées technologiques / Mulango IA — décembre 2026**

Tu as commenté **APP** sous notre vidéo ? Voici le tutoriel et les **prompts à copier** pour construire une petite application de gestion des commandes. Tu peux adapter la méthode à une boutique, une école, une église ou un restaurant.

> **À savoir :** Claude peut générer du code et aider à construire une application, mais **ce n'est pas la garantie d'une application fiable ou publiée en quelques secondes**. Il faut tester, sécuriser les données et utiliser un hébergement adapté. Certains outils nécessitent un abonnement ou des crédits.

## 1. Choisir ton outil

**Pour commencer simplement :** ouvre [Claude](https://claude.ai/) et présente ton idée. Selon les fonctions disponibles pour ton compte, Claude peut proposer une interface ou un prototype.

**Pour un projet de développement structuré :** installe [Claude Code](https://code.claude.com/docs/en/overview) dans Visual Studio Code et ouvre un dossier de projet. Claude Code pourra aider à créer les fichiers, exécuter des commandes et préparer les tests, sous ton contrôle.

## 2. Prompt n° 1 — Créer une application de boutique

Copie et adapte ce texte :

```text
Tu es un développeur full-stack expérimenté. Aide-moi à créer une
application web responsive de gestion de commandes pour ma boutique.

Fonctions :
1. Tableau de bord avec commandes du jour et total des ventes.
2. Gestion des produits : nom, prix, stock et disponibilité.
3. Gestion des clients : nom, téléphone et historique des commandes.
4. Création de commandes avec lignes, quantité, total et statut.
5. Recherche et filtres.
6. Interface en français, agréable sur téléphone et ordinateur.

Commence par me proposer un plan technique et les écrans.
Utilise des DONNÉES FICTIVES pour le prototype.
Ne publie rien, ne crée aucun compte externe et ne dépense rien
sans mon accord.

Explique les prérequis, les outils, les limites et les commandes.
Si tu peux créer le projet dans un environnement de développement,
crée le code et les tests, puis indique comment le lancer.
Sinon, fournis les fichiers nécessaires et les instructions claires.
```

## 3. Prompt n° 2 — Ajouter une commande WhatsApp

```text
Dans l'application de boutique, ajoute un bouton « Commander sur
WhatsApp » sur chaque produit et dans le panier.

Au clic, ouvre WhatsApp avec un message PRÉREMPLI contenant :
le nom du produit, la quantité, le total et une référence de
commande fictive.

Le numéro de la boutique doit venir d'un paramètre de configuration,
pas d'un numéro inventé. Valide et encode les données du lien.
Ne transmet aucune donnée sensible sans permission.
Ajoute des tests et montre le résultat sur mobile.
```

Note : un bouton WhatsApp ouvre une conversation préremplie ; il n'enregistre pas nécessairement la commande dans ton application. Pour automatiser les commandes WhatsApp de manière plus avancée, il faut étudier les API officielles et leurs autorisations.

## 4. Prompt n° 3 — Tester et corriger

```text
Vérifie maintenant mon projet avant publication.

- Lance les tests disponibles ou crée des tests utiles.
- Vérifie le calcul des totaux, les prix, les quantités et le stock.
- Vérifie les messages d'erreur et les données manquantes.
- Teste l'affichage téléphone/tablette/ordinateur.
- Vérifie les entrées utilisateur et la sécurité de base.
- Signale ce que tu n'as PAS pu tester.

N'affirme pas « prêt pour production » sans résultat vérifiable.
Corrige les erreurs trouvées, puis présente un compte rendu.
```

## 5. Prompt n° 4 — Préparer la publication

```text
Je veux rendre mon application accessible en HTTPS.

Évalue les options d'hébergement adaptées à la technologie réellement
utilisée et propose un déploiement de préproduction (preview).
Indique les coûts éventuels, secrets d'environnement, configuration
de la base de données et sauvegardes.

N'utilise pas de vraies données clients pour les tests.
Ne publie pas en production avant ma confirmation explicite.
Après validation, explique comment obtenir et partager l'URL.
```

**Important :** une application affichée dans une démonstration n'est pas automatiquement accessible au public. Une base de données persistante, une authentification et des contrôles d'accès sont nécessaires si tu enregistres de vraies commandes et des données personnelles.

## 6. Checklist avant d'envoyer le lien à des clients

- [ ] Le lien HTTPS fonctionne sans outils de développement.
- [ ] Les commandes sont enregistrées correctement et persistent.
- [ ] Les calculs sont testés.
- [ ] Les mots de passe et clés API ne sont pas dans le code public.
- [ ] Les utilisateurs ne peuvent voir que leurs propres données.
- [ ] Les informations personnelles sont protégées et les sauvegardes prévues.
- [ ] L'interface est lisible sur téléphone.
- [ ] Les conditions de service et les éventuels coûts sont compris.

## 7. Autres idées à construire avec le même processus

- **École :** inscriptions et suivi des paiements, avec contrôles d'accès.
- **Restaurant :** carte, panier, réservation ou commande.
- **Église :** annonces, événements, inscriptions et calendrier.
- **Petite entreprise :** devis, stocks et facturation.
- **Association :** membres et contributions avec confidentialité.

La même méthode s'applique : **décrire → prototyper → corriger → tester → sécuriser → publier**.

## 8. Automatisation Facebook — Mot-clé APP

Dans **Meta Business Suite → Messagerie → Automatisations → Réponse aux commentaires**, si cette option est disponible :

- **Nom :** Guide APP — Créer son application avec Claude
- **Canal :** Messenger
- **Mot-clé :** APP
- **Message privé :** lien vers ce guide et résumé des étapes
- **Réponse publique :** demander de vérifier les messages privés

Teste depuis un compte qui n'administre pas la page. Une règle de réponse aux commentaires ne prouve pas automatiquement que la personne est abonnée.

---

**Mulango IA — Avancées technologiques**  
Création d'applications avec Claude : tutoriel pédagogique indépendant de Claude et de Meta.
