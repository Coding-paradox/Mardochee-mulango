# 💻 APPLI — Créer une application PC avec Claude Artifacts

**Guide gratuit pour les abonnés d'Avancées technologiques · Mulango IA · 1er décembre 2026**

Tu viens de commenter **APPLI** sous notre vidéo ? 👋 Voici le guide promis pour transformer une idée en une application utilisable sur un ordinateur Windows ou Mac.

> **À connaître :** Depuis le 24 novembre 2026, Anthropic déploie en **bêta** la fonction « Install as app » dans Claude Desktop. Un Artifact compatible peut s'ouvrir dans une fenêtre indépendante avec sa propre icône. Il ne s'agit pas automatiquement d'un fichier exécutable autonome ni d'une application fonctionnant hors ligne : Claude Desktop, une connexion et une session Claude restent nécessaires.

## 1. Ce qu'il te faut

- Un PC **Windows** ou **Mac** ; cette fonction n'est pas disponible pour Linux, Android ou iOS au lancement.
- L'application **Claude Desktop**, version **6.28899.0 ou ultérieure**, et un compte Claude connecté.
- Une connexion Internet.
- Quelques minutes pour concevoir, tester et installer un premier Artifact.

La fonction est annoncée en bêta sur les offres Free, Pro, Max, Ultra, Team et Enterprise, sous réserve du déploiement effectif et des réglages de l'organisation. Les échanges avec Claude restent soumis aux limites du forfait.

## 2. Mettre Claude Desktop à jour

Télécharge Claude depuis son site officiel : https://claude.com/download

Dans **Windows**, ouvre Claude Desktop, puis le menu **☰ → Help → Check for Updates**. Sur Mac : **Claude → Check for Updates**.

Si « Install as app » n'apparaît pas malgré la mise à jour, la fonctionnalité peut ne pas encore être active sur ton compte ou l'Artifact peut ne pas être compatible.

## 3. Demander à Claude de construire une petite application

Ouvre une conversation dans Claude Desktop et copie ce prompt :

```text
Crée un Artifact interactif en français : un mini tableau de bord
pour organiser mes tâches quotidiennes.

Je veux :
- une zone pour ajouter une nouvelle tâche ;
- un bouton pour marquer une tâche comme terminée ;
- un bouton pour supprimer une tâche ;
- un compteur de tâches terminées ;
- une interface moderne, lisible, adaptée à une petite fenêtre.

Commence par une version simple et fonctionnelle.
Ne demande aucun accès à mes fichiers ni à mon ordinateur.
```

Claude peut produire un **Artifact** prévisualisable. Essaie chaque bouton et demande des corrections si nécessaire.

**Conseil :** commence avec une application sans accès au système : pas de clés API, pas de dossier personnel, pas de mots de passe.

## 4. Installer l'Artifact comme application sur ton PC

1. Ouvre l'Artifact dans la fenêtre principale de **Claude Desktop**.
2. Ouvre le **menu de son titre** (ou fais un clic droit sur l'Artifact).
3. Choisis **Install as app**. L'option peut aussi se trouver dans **Share**.
4. Clique sur **Install** pour confirmer.
5. Sur **Windows**, retrouve ton outil dans le menu **Démarrer → Claude Apps** ou via son raccourci de bureau. Sur Mac, cherche le dossier **Claude Apps** dans Applications.

L'outil possède alors sa propre fenêtre. Il utilise toujours ton compte Claude et peut se mettre à jour lorsque son Artifact d'origine change.

## 5. Comprendre les autorisations

Les applications installées peuvent demander différentes permissions. Réfléchis avant d'accepter :

| Niveau | Possibilités |
|---|---|
| Par défaut | Capacités proches de celles d'un navigateur |
| Permissions de l'application | Notifications, raccourcis clavier, fenêtre au premier plan, etc. |
| Accès complet à l'ordinateur | Exécution de programmes et lecture, modification ou suppression de fichiers, sous réserve des contrôles applicables |

⚠️ **Ne donne jamais « Full access » à une application dont tu ne comprends pas le fonctionnement.** Anthropic n'examine pas chaque application avant son installation. Les permissions peuvent devoir être confirmées de nouveau après une mise à jour.

## 6. Si ça ne fonctionne pas

**Je ne vois pas « Install as app ».**  
Mets Claude Desktop à jour, vérifie que tu n'utilises pas seulement le navigateur et que l'Artifact est compatible. Sur Team et Enterprise, un administrateur peut limiter l'option.

**Mon application ne fonctionne pas hors ligne.**  
C'est normal : pour ouvrir les apps installées, Claude demande une connexion Internet et une session active.

**Est-ce un vrai .exe Windows indépendant ?**  
Non, pas nécessairement. Ici, l'Artifact s'ouvre comme une application de bureau gérée par Claude. Ne confonds pas cette fonction avec la création d'un programme autonome distribué en dehors de Claude.

**Puis-je installer n'importe quel Artifact ?**  
Non. Certains types, comme Claude Docs, Slides et Sheets, ne sont pas installables actuellement.

**L'application peut-elle accéder à tous mes fichiers ?**  
Seulement selon les permissions accordées et les règles applicables. Refuse les accès inutiles.

## 7. Liste de vérification

- [ ] Claude Desktop est installé et mis à jour.
- [ ] Je suis connecté à mon compte Claude.
- [ ] J'ai créé un Artifact simple et testé ses fonctionnalités.
- [ ] J'ai choisi « Install as app » et confirmé l'installation.
- [ ] J'ai retrouvé mon application dans Windows ou Mac.
- [ ] Je n'ai accordé aucune permission inutile.

## Références officielles

- [Anthropic — Turn artifacts into Mac and Windows apps, 24 novembre 2026](https://claude.com/resources/articles/install-as-app)
- [Centre d'aide Claude — Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app)
- [Télécharger Claude Desktop](https://claude.com/download)

---

🎬 **Tu as découvert ce guide grâce à Mulango IA ? Abonne-toi à Avancées technologiques pour d'autres tutoriels sur les intelligences artificielles !**

*Guide pédagogique indépendant, sans affiliation avec Anthropic ou Meta. Les fonctionnalités et conditions peuvent évoluer.*
