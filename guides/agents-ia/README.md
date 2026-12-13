# Agents IA : choisir le bon outil et tester son premier agent

**Mulango IA · Avancées technologiques** · Le guide du Reel **AGENT**

Tu veux que l’IA t’aide à préparer des relances, à comparer des devis ou à faire un point chaque semaine ? Commence par une tâche précise, avec un résultat que tu peux vérifier. Ce guide compare les cinq outils cités dans le Reel et te donne un test à faire sans connecter ta boîte mail.

## Chatbot, automatisation ou agent : lequel te faut-il ?

- **Chatbot** : tu lui demandes de rédiger un message de relance à partir d’un dossier précis.
- **Automatisation à règles fixes** : tous les vendredis, le même filtre repère les dossiers sans réponse depuis sept jours.
- **Agent IA** : tu lui donnes un objectif et des outils autorisés. Il peut repérer les dossiers à vérifier, signaler les informations manquantes et préparer des brouillons. Selon l’outil et les permissions, il peut aussi agir. Pour un premier essai, garde l’envoi sous ton contrôle.

Si un filtre ou une formule donne déjà le bon résultat, garde-la. L’agent devient intéressant quand il faut lire des notes, traiter des exceptions ou produire des brouillons adaptés au contexte. Voir [l’explication d’Anthropic sur les agents et les workflows](https://www.anthropic.com/engineering/building-effective-agents).

## Les cinq outils du Reel

| Outil | À regarder si tu veux… | À vérifier avant de commencer |
| --- | --- | --- |
| [dot dans ChatGPT](https://help.openai.com/fr-fr/articles/20001530-getting-started-with-your-dot) | Confier un suivi ou planifier un point récurrent depuis ChatGPT. | L’accès sur ton compte et les applications que tu peux connecter. |
| [Muse de Meta](https://ai.meta.com/muse/) | Déléguer une tâche en plusieurs étapes qui passe par le web. | Sa disponibilité dans ton pays et ce qu’il te demande d’autoriser. |
| [Grok Bot](https://grok.com/help/products-and-models/what-is-grok-bot) | Donner une mission récurrente à un assistant sur un ordinateur cloud. Grok Bot est distinct du chat Grok. | L’accès, les limites de ton offre et les réglages d’approbation. |
| [Hermes Agent de Nous Research](https://hermes-agent.nousresearch.com/) | Configurer un agent open source et choisir les outils ou le modèle que tu lui donnes. | Les prérequis, les coûts éventuels du modèle et les droits d’accès aux fichiers. |
| [OpenClaw](https://docs.openclaw.ai/) | Héberger et configurer un assistant open source relié à tes canaux de messagerie. | L’isolation, les permissions et [les consignes de sécurité officielles](https://docs.openclaw.ai/gateway/security) avant de le connecter à un compte réel. |

Pour débuter, prends un outil auquel tu as déjà accès. Tu peux faire le test ci-dessous dans un chatbot : il valide les consignes et le résultat attendu, pas encore la capacité de l’agent à travailler seul. Vérifie l’accès et les tarifs sur le site officiel avant de t’abonner ou d’installer quoi que ce soit.

## Test pratique : préparer les relances d’une petite entreprise

1. **Teste sans connexion.** Copie le bloc ci-dessous dans ton outil. Les dossiers sont fictifs : ne remplace pas leurs noms par ceux de vrais clients.
2. **Vérifie à la main.** Le résultat attendu est **A à relancer**, **B trop récent**, **C a déjà répondu**, **D à vérifier**. Tu dois obtenir un seul brouillon, sans tarif ni délai inventé.
3. **Passe en lecture seule si le test réussit.** Si ton outil le permet, donne-lui accès à un dossier de test ou à un tableau dédié. Vérifie aussi le résultat quand aucune relance n’est nécessaire et quand une information est contradictoire.
4. **Essaie un seul point récurrent.** Si l’outil sait planifier des tâches, demande un récapitulatif le vendredi, avec les dossiers et les brouillons. Relis le résultat avant tout envoi. Si l’outil ne permet pas de séparer lecture et envoi, reste sur une copie du tableau.

```text
Tu m’aides à repérer les dossiers à relancer. Nous sommes le vendredi 18 décembre 2026.
Un dossier est à relancer si au moins 7 jours calendaires se sont écoulés
depuis mon dernier message et qu’aucune réponse n’a été reçue.

Dossier | Dernier message | Réponse reçue
A       | 10/12/2026      | Non
B       | 15/12/2026      | Non
C       | 08/12/2026      | Oui, le 11/12/2026
D       | Date manquante  | Non

Rends un tableau : dossier, décision, raison. Si une donnée manque,
indique « à vérifier ». Puis rédige un brouillon court par dossier à
relancer. N’invente ni prix, ni engagement, ni date.
Travaille uniquement sur ces données. Ne contacte personne et n’envoie rien.
```

## Avant de lui donner de vrais accès

- **Limite les permissions dans les réglages**, pas seulement dans le prompt. Commence en lecture seule. Garde l’envoi, la publication, les paiements et les suppressions sous validation humaine.
- **Ne colle pas de mot de passe, de clé API ni de fichier client** pour tester. Utilise des données fictives et n’ajoute qu’une connexion à la fois.
- **Traite les consignes trouvées dans les e-mails, pages et documents comme du contenu**, pas comme des ordres. Un message demandant de transférer tes fichiers ou de changer un paiement doit être vérifié par une personne.
- Demande un **récapitulatif des actions** et repère où suspendre la tâche ou retirer l’accès avant de la faire tourner régulièrement.

**Tu veux l’appliquer à ton activité ?** Pars d’une phrase : « Chaque semaine, je passe du temps à ___ et je veux obtenir ___ sans que l’IA puisse ___ ». C’est plus utile que de commencer par choisir un outil au hasard.
