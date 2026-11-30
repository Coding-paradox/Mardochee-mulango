# 💬 Automatiser « commente CLIENT → reçois le guide »

> Pour **Avancées technologiques**, Facebook / Messenger. Vérifiez les libellés exacts disponibles dans votre Meta Business Suite : les options et leur déploiement peuvent varier selon la Page et la région. Le paramétrage de votre Page n'a pas été effectué par ce dépôt.

## Parcours recommandé

```text
VIDÉO FACEBOOK publiée
       ↓
Une personne commente : CLIENT
       ↓
Meta Business Suite (si l'option « Comment to message » est disponible)
       ├── Réponse publique : « Merci ! Consulte tes messages privés. »
       └── Message privé Messenger avec le lien du guide
       ↓
La personne ouvre GitHub et suit le tutoriel
```

Ce parcours facilite l'accès au guide, mais **n'atteste pas** que la personne suit déjà la Page.

## Configuration dans Meta Business Suite

1. Ouvrez [Meta Business Suite](https://business.facebook.com/) et choisissez la Page concernée.
2. Allez dans **Messagerie → Automatisations → Créer une automatisation** (intitulés variables).
3. Recherchez une automatisation de type **« Comment to message »** / **commentaire vers message privé**, si votre compte la propose.
4. Sélectionnez la publication ou la vidéo concernée, ou le périmètre pris en charge.
5. Ajoutez le mot-clé `CLIENT` ; prévoyez les variantes `client` et `Client` si le système est sensible à la casse.
6. Configurez une réponse publique **uniquement si une action de réponse publique est offerte** ; sinon utilisez la réponse privée et ne promettez pas de commentaire automatique.
7. Configurez le **message Messenger** avec le lien direct du guide.
8. Activez l'automatisation et testez depuis un compte qui n'administre pas la Page. Vérifiez une seule réponse, le bon lien, et le respect des règles de messagerie.

Si l'option commentaire → message est absente de votre compte, le **message automatique déclenché par un mot dans un DM** peut servir de solution de repli : demandez à l'internaute d'envoyer `CLIENT` dans Messenger. Ne confondez pas automatisation des messages entrants et automatisation des commentaires.

## Messages prêts à copier

### Appel à l'action oral dans la vidéo

> « Tu veux créer toi aussi un avatar qui parle, bouge et présente tes vidéos ? Écris **CLIENT** en commentaire et regarde tes messages privés pour recevoir notre guide gratuit. Et abonne-toi à **Avancées technologiques** pour la suite ! »

### Légende Facebook

> 🎬 Tu veux fabriquer ton propre avatar IA parlant ? 🤖
>
> Écris **CLIENT** en commentaire pour recevoir le guide gratuit en message privé ! 📩
>
> 🔔 Abonne-toi à **Avancées technologiques** pour nos prochains tutoriels.
>
> #MulangoIA #AvanceesTechnologiques #AvatarIA #IntelligenceArtificielle #Tutoriel

### Réponse publique (si disponible)

> Merci pour ton intérêt ! 📩 Consulte tes messages privés et vérifie aussi les demandes de messages. Bienvenue sur **Avancées technologiques** ! 🚀

### Message privé automatique

> Salut 👋 Merci d'avoir commenté **CLIENT** !
>
> Voici le guide gratuit pour créer un avatar IA parlant et monter une vidéo comme la nôtre :
>
> **LIEN_DU_GUIDE**
>
> 🔔 Si ce contenu t'aide, pense à suivre **Avancées technologiques**. Bonne création ! 🎬

Remplacez `LIEN_DU_GUIDE` par l'URL réelle du README public du guide.

### Variante si le déclencheur commentaire → DM n'est pas disponible

> Tu veux le guide ? Envoie simplement **CLIENT** en message privé à notre Page **Avancées technologiques**. 📩

Configurez alors une réponse automatique de mot-clé **dans la messagerie** (et non depuis les commentaires).

## Peut-on obliger le visiteur à suivre la Page avant l'envoi ?

**Ne considérez pas cela comme acquis.** Dans le parcours standard décrit ici, aucune preuve technique ne permet d'affirmer que le commentaire d'un internaute fournit une réponse fiable et universelle à « cet utilisateur suit-il ma Page ? ».

- Un commentaire, un like, une réaction ou un clic sur « Je suis abonné » ne prouve pas automatiquement un abonnement.
- Un lien GitHub **public** reste accessible à toute personne à qui il a été transmis.
- Ne présentez pas une demande de suivi comme une vérification d'accès automatisée.
- Vous pouvez **inviter** la personne à suivre la Page et envoyer le guide librement ; c'est le parcours recommandé.
- Si vous exigez une condition d'accès réelle, elle nécessite une solution d'authentification et une **preuve d'abonnement vérifiable et autorisée par Meta**. Sans cette preuve, ne bloquez pas l'accès en prétendant qu'il y a une vérification.

### Précautions techniques

- Limitez la répétition de messages ; respectez les contraintes de Meta sur les réponses privées et les fenêtres de messagerie.
- Ne demandez jamais à un abonné son mot de passe Facebook.
- Si un internaute ne reçoit rien, vérifiez le spam Messenger, les demandes de messages, les autorisations de la Page et les paramètres d'automatisation.
- Si l'utilisateur dit « stop », ne tentez pas de le relancer hors de ses consentements.
- Testez d'abord en conditions réelles avec un commentaire unique.

## Sources

- [Meta : configuration des automatisations de messagerie](https://fr-fr.facebook.com/business/learn/lessons/meta-business-suite-inbox-insights)
- [Meta Graph API : commentaire et réponses privées](https://developers.facebook.com/docs/graph-api/reference/comment)
- [Meta : messagerie des Pages](https://fr-fr.facebook.com/business/news/pages-messaging-tips)

**État :** tutoriel de configuration, pas une automatisation Meta déjà activée.
