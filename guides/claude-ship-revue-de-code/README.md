# 🚀 CLAUDE — Comprendre et utiliser Claude Ship pour relire son code

**Guide gratuit d'Avancées technologiques — édition du 30 novembre 2026.**

Tu as écrit **CLAUDE** sous notre vidéo ? Bienvenue ! Voici comment utiliser l'IA comme **assistant de revue de code**, sans lui confier aveuglément la sécurité de ton application.

> ⚠️ **À savoir :** Claude Ship a été présenté le **23 novembre 2026**. Les fonctionnalités et l'accès peuvent varier selon le plan, les autorisations et le déploiement de l'offre. Certaines fonctionnalités sont encore en bêta. Le tutoriel ci-dessous comprend **une simulation pédagogique de pull request**, pas une preuve qu'un correctif précis a été exécuté sur un dépôt réel.

## Ce que tu vas apprendre

1. Préparer un petit projet et une branche Git.
2. Créer une **pull request** sur GitHub.
3. Demander l'aide de **Claude Code / Claude Ship** pour revoir les changements.
4. Examiner un correctif suggéré et exécuter les tests.
5. Décider humainement de l'approbation et de la fusion.

## Les outils nécessaires

- Un compte **GitHub** et un dépôt de test (évite les secrets et les données réelles).
- **Git** installé.
- Un éditeur comme **Visual Studio Code**.
- **Node.js** pour l'exemple TypeScript ci-dessous.
- Un accès à **Claude Code** et, si disponible sur ton compte et ton équipe, **Claude Ship**.

**Documentation officielle :** [présentation Claude Ship par Anthropic](https://claude.com/resources/articles/introducing-claude-ship).

## Étape 1 : créer un exemple TypeScript

Dans un dossier de démonstration :

```bash
mkdir demo-claude-review
cd demo-claude-review
git init
npm init -y
npm install -D typescript @types/node
npx tsc --init
```

Crée le fichier `user.ts` :

```ts
type User = { id: number; name: string };

const users: User[] = [{ id: 1, name: "Mulango" }];

// ⚠️ Bug intentionnel de démonstration : aucun contrôle si user est absent.
export function getUserName(id: number): string {
  const user = users.find((item) => item.id === id);
  return user!.name;
}
```

Le `!` dit au compilateur de faire confiance au développeur, mais **une erreur peut survenir à l'exécution** si l'ID n'existe pas.

## Étape 2 : ouvrir une pull request

Crée une branche, puis ajoute le fichier :

```bash
git switch -c demo/revue-claude
git add user.ts
git commit -m "demo: ajouter getUserName"
```

Il faut ensuite connecter le dépôt local à un dépôt GitHub de test, pousser la branche et ouvrir une **pull request** vers la branche principale. Exemple une fois le remote configuré :

```bash
git push -u origin demo/revue-claude
```

Sur GitHub : **Pull requests → New pull request → Compare & pull request**.

> Si ton dépôt est vide, commence par un commit initial sur la branche principale avant de créer la branche de démonstration.

## Étape 3 : demander une revue à Claude

Dans **Claude Code**, depuis ton projet, ouvre la commande adaptée à ta version et à ton accès. La présentation de Claude Ship indique notamment la commande **`/ship`** pour aider à préparer et suivre le travail autour d'une pull request.

```text
/ship
```

Si cette commande n'existe pas sur ton compte ou ton installation, consulte la documentation Claude Code et utilise un prompt de revue classique à la place :

```text
Examine le diff de cette pull request.
Cherche les erreurs d'exécution possibles, problèmes de sécurité,
tests manquants et incohérences de types.
Propose un correctif minimal et explique le risque.
Ne fusionne rien sans ma confirmation.
```

**Important :** les capacités d'agent, les permissions GitHub et les vérifications diffèrent selon la configuration. Claude peut signaler des problèmes ou proposer des changements ; ne présume pas qu'il a modifié ou validé ton dépôt.

## Étape 4 : comprendre le correctif proposé

Pour notre exemple, une option plus sûre serait :

```ts
type User = { id: number; name: string };

const users: User[] = [{ id: 1, name: "Mulango" }];

export function getUserName(id: number): string | null {
  const user = users.find((item) => item.id === id);
  return user?.name ?? null;
}
```

Cette version **gère le cas de l'utilisateur absent**, mais change également le type de retour. Vérifie le code qui appelle la fonction avant d'adopter ce correctif.

## Étape 5 : tester avant de fusionner

Vérifie au minimum :

```bash
npx tsc --noEmit
```

Crée aussi un test métier pour un **ID présent** et un **ID absent**. Un typage réussi ne remplace pas des tests. Si le projet dispose déjà de scripts de test :

```bash
npm test
```

La présence de `npm test` dépend de la configuration de ton projet : le `package.json` créé par défaut ne contient pas nécessairement de suite de tests valide.

Relis ensuite le diff dans GitHub, vérifie les autorisations et les risques de sécurité, puis fais approuver et fusionner la pull request par une personne autorisée.

## Ce qu'il faut retenir

| Étape | Responsabilité de l'IA | Responsabilité humaine |
|---|---|---|
| Revue | Repérer des risques et donner des explications | Vérifier le contexte |
| Correctif | Suggérer du code | Approuver et tester |
| Validation | Aider sur les contrôles disponibles | Décider si le code peut être fusionné |
| Sécurité | Signaler certaines failles possibles | Contrôler les droits, les secrets et les risques |

**Ne publie jamais tes clés API, mots de passe ou données privées dans une démonstration.**

## 🎬 Rejoins Avancées technologiques

Cette vidéo et ce tutoriel sont proposés par **Avancées technologiques** avec **Mulango IA**.

💬 Sous la vidéo, écris **CLAUDE** pour demander le guide.  
🔔 **Abonne-toi à Avancées technologiques !**

La remise automatique du lien n'est effective qu'une fois l'automatisation Facebook configurée et testée. Le lien GitHub public est consultable sans preuve d'abonnement.

### Références

- [Anthropic — Introducing Claude Ship (23 novembre 2026)](https://claude.com/resources/articles/introducing-claude-ship)
- [Claude Code — documentation](https://code.claude.com/docs)
- [GitHub — à propos des pull requests](https://docs.github.com/fr/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

**Guide pédagogique indépendant**, non affilié à Anthropic, GitHub ou Meta.
