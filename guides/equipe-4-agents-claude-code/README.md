# 🤖 ÉQUIPE — Construire 4 agents IA avec Claude Code

**Tutoriel original Mulango IA — Avancées technologiques — 4 décembre 2026**

Tu as commenté **ÉQUIPE** ? Voici le guide promis pour construire une équipe de quatre spécialistes avec **Claude Code**. La vidéo de référence présente un *veilleur*, un *auteur*, un *agent communauté* et un *coach*. Nous reprenons **ces rôles**, mais nous ne prétendons pas utiliser le système privé « AIOS » présenté par l'autre créateur.

## 🎬 La vidéo tutorielle Mulango IA

Le lien de notre **vidéo originale, avec les étapes de création**, figure ici :

**[▶️ Regarder le tutoriel vidéo Mulango IA (1 min 03 s)](https://d2ol7oe51mr4n9.cloudfront.net/user_3MYry4ZIZSeuqV3ZAnWfHGo4h8C/5440cdbc-fc4f-44a5-8f95-3349e4d6b7f2.mp4)**

## 1. Installer Claude Code

- Sur **Windows**, ouvre **Visual Studio Code** et son terminal PowerShell.
- Suis les instructions officielles : https://code.claude.com/docs/en/overview
- Connecte ton compte Claude (les limites et coûts éventuels dépendent du plan et du mode de facturation).
- Ouvre un dossier dédié à l'équipe, avec des exemples de données non confidentielles.

Tu peux vérifier l'installation dans ton terminal :

```powershell
claude --version
claude
```

Si Claude n'est pas installé, consulte les instructions officielles : la commande d'installation varie suivant le système.

## 2. Comprendre les 4 rôles

| Agent | Travail | Résultat | Limite |
|---|---|---|---|
| **VEILLEUR** | Identifier les sujets et tendances pertinents | `veille.md` avec liens et dates | Accès Web/plateformes selon autorisations |
| **AUTEUR** | Transformer le rapport de veille en script | `script.md` | Ne pas inventer de chiffres ou faits |
| **COMMUNAUTÉ** | Proposer des réponses aux commentaires | `reponses.md` | Aucun envoi sans approbation |
| **COACH** | Résumer les priorités et échéances | `priorites.md` | Ne pas promettre une exécution autonome sans planification |

## 3. Créer des sous-agents Claude Code

Dans une **session interactive de Claude Code**, utilise :

```text
/agents
```

Cette commande ouvre la configuration des sous-agents. Crée quatre agents nommés `veilleur`, `auteur`, `communaute` et `coach`. Tu peux aussi créer des fichiers Markdown dans **`.claude/agents/`** selon la documentation officielle.

Fichiers de configuration prêts à copier :

- [VEILLEUR](agents/veilleur.md)
- [AUTEUR](agents/auteur.md)
- [COMMUNAUTÉ](agents/communaute.md)
- [COACH](agents/coach.md)

Dans la configuration des agents, n'autorise que les outils nécessaires à chaque rôle. Un agent de veille ne devrait pas avoir le droit de publier, et un agent communautaire ne devrait pas pouvoir envoyer des messages sans confirmation.

## 4. Lancer un premier workflow avec une consigne unique

Après avoir créé les quatre sous-agents, colle cette instruction dans Claude Code :

```text
Tu es le coordinateur de mon équipe de quatre agents :
veilleur, auteur, communaute et coach.

Objectif : préparer UNE publication Facebook pour la page
« Avancées technologiques » à partir de sujets vérifiables.

1. Demande au veilleur de proposer 3 nouvelles idées,
   en citant les sources et dates exactes.
2. Demande à l'auteur d'écrire un script de 50 à 60 secondes
   pour le meilleur sujet, en n'inventant aucun fait.
3. Demande à l'agent communaute de préparer 3 réponses
   possibles à des commentaires fictifs.
4. Demande au coach un plan de travail avec les priorités,
   le responsable humain et la prochaine étape.
5. Sauvegarde dans ce dossier quatre fichiers :
   veille.md, script.md, reponses.md et priorites.md.

IMPORTANT : n'envoie pas de message réel, ne publie rien,
ne connecte aucun compte sans me le demander et
attends mon approbation avant chaque action publique.
Si l'un des agents n'est pas disponible, signale-le.
```

Ce workflow décrit une **délégation possible**, pas une garantie que tous les sous-agents sont activés dans tous les forfaits.

## 5. Ajouter des sources et connecteurs, avec prudence

Pour surveiller Instagram, TikTok, YouTube et analyser des données réelles, il faut des **sources publiques autorisées ou des connecteurs compatibles**.

- Pour les statistiques de ta chaîne YouTube, un connecteur tel que vidIQ peut être pertinent **si tu l'as relié et autorisé**.
- Pour Facebook/Instagram, utilise des outils officiels et les permissions que Meta fournit ; un simple agent Claude ne peut pas voir tes commentaires privés sans connexion.
- Un rapport de veille doit comporter **source, URL, date de publication, date de consultation et statut de vérification**.

Ne récupère pas de vidéos protégées sans autorisation et respecte les règles d'accès des plateformes.

## 6. Planifier des tâches, seulement après les tests

Claude Code propose des mécanismes de tâches planifiées, dont certains s'exécutent dans le cloud. **Une tâche locale ne fonctionne pas lorsque le PC est éteint**. Le fonctionnement cloud dépend de l'accès du compte et du service.

Guide officiel : https://code.claude.com/docs/en/scheduled-tasks

Commence par une exécution manuelle et vérifie tous les fichiers. Ensuite seulement, configure éventuellement :
- Veilleur : 07:00, heure **Africa/Lubumbashi**
- Coach : 08:00, heure **Africa/Lubumbashi**
- Bilan : 19:40, heure **Africa/Lubumbashi**

Ces horaires sont inspirés de la vidéo étudiée. Les horaires ne sont **pas réellement programmés par ce guide**.

## 7. Checklist de sécurité

- [ ] Une source est citée pour chaque affirmation publique.
- [ ] Les agents n'accèdent qu'aux systèmes autorisés.
- [ ] Aucune réponse à un abonné n'est envoyée sans accord.
- [ ] Aucune vidéo n'est publiée automatiquement.
- [ ] Les secrets, tokens et mots de passe ne figurent pas dans les prompts.
- [ ] La tâche planifiée, lorsqu'elle existe, est confirmée dans l'interface.
- [ ] Les résultats sont contrôlés humainement avant diffusion.

## Pour aller plus loin

- [Documentation des sous-agents Claude Code](https://code.claude.com/docs/en/sub-agents)
- [Introduction officielle à Claude Code](https://code.claude.com/docs/en/overview)
- [Tâches programmées Claude Code](https://code.claude.com/docs/en/scheduled-tasks)
- [Conseils officiels sur les sous-agents](https://claude.com/resources/articles/subagents-in-claude-code)

**Signature : Mulango IA — Avancées technologiques (@avanceestechnologiques).**

Guide original et indépendant. Les rôles présentés dans la vidéo source sont repris pour les expliquer, et non pour se faire passer pour le créateur original ou son système AIOS.
