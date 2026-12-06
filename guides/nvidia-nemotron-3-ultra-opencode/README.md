# NVIDIA Nemotron 3 Ultra : ton premier test dans OpenCode

*Par Mulango IA · Avancées technologiques · Accès vérifié le 6 décembre 2026*

Dans la vidéo, on demande à **Nemotron 3 Ultra** de créer une page web. Voici comment reproduire la démo sur Windows, dans le terminal de **VS Code**, sans télécharger le modèle ni avoir une carte graphique NVIDIA.

> **Ce qui a changé depuis la vidéo :** le catalogue actuel d’OpenCode ne liste plus « Nemotron 3 Ultra Free » parmi ses offres gratuites. On garde **OpenCode** comme outil et on passe par **OpenRouter** pour accéder au même modèle. Son catalogue affiche la variante `:free` à **0 $ en entrée et en sortie** à la date de vérification. L’accès gratuit est limité et peut changer.

## 1. Installe OpenCode

Avec Node.js et npm déjà installés, ouvre le terminal PowerShell de VS Code :

```powershell
npm install -g @opencode/cli
opencode --version
```

Si tu ne veux pas installer Node.js pour ce test, récupère le binaire Windows sur la [page officielle d’installation](https://opencode.ai/docs/).

## 2. Crée une clé API OpenRouter

Connecte-toi à [OpenRouter → API Keys](https://openrouter.ai/keys), crée une clé et copie-la. Ne colle pas la clé dans une conversation, dans un fichier du projet, dans une capture ou sur GitHub.

Si tu veux rester à 0 $, ne recharge pas de crédits pour ce test et vérifie que le modèle choisi porte bien le suffixe `:free`.

## 3. Ouvre un dossier de test et connecte le fournisseur

Dans le terminal de VS Code, place-toi dans le dossier où tu ranges tes projets, puis lance :

```powershell
mkdir demo-nemotron
cd demo-nemotron
opencode
```

Dans **OpenCode** (pas dans PowerShell), tape `/connect`, sélectionne **OpenRouter**, puis colle ta clé dans l’écran de connexion.

## 4. Choisis le bon modèle

Dans OpenCode, tape `/models`. Cherche **Nemotron 3 Ultra (free)** sous **OpenRouter**. L’identifiant du modèle côté OpenRouter est :

```text
nvidia/nemotron-3-ultra-550b-a55b:free
```

Si la version gratuite n’apparaît pas, vérifie [la fiche du modèle](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) avant de continuer. Ne sélectionne pas par défaut la version sans `:free`. Une erreur `429` peut signaler un quota atteint ou un service saturé : attends avant de réessayer au lieu de basculer sur une version payante.

## 5. Lance la démo

Copie ce prompt dans OpenCode :

```text
Dans ce dossier de test, crée la page d’accueil d’une application fictive de gestion de tâches appelée Orbit.

Utilise seulement HTML et CSS. Crée index.html et style.css.
Fais une page sombre et responsive, avec un titre, un bouton « Découvrir »
qui descend vers la section des fonctionnalités, et trois cartes.
N’installe rien, ne publie rien et ne modifie aucun autre fichier.
À la fin, indique les fichiers créés et deux points à vérifier dans le navigateur.
```

Relis les changements avant de les accepter. Ouvre `index.html` dans ton navigateur, vérifie le lien du bouton et réduis la fenêtre pour contrôler la version mobile.

## Ce qu’il faut retenir

- **OpenCode** est l’outil qui travaille dans ton dossier. **Nemotron** est le modèle qui génère les réponses. **OpenRouter** donne accès au modèle à distance.
- NVIDIA indique une fenêtre de contexte allant jusqu’à **1 million de tokens**. C’est la quantité de texte que le modèle peut prendre en compte dans certaines conditions, pas un quota gratuit ni une garantie que chaque configuration pourra traiter autant.
- NVIDIA publie les poids du modèle. Cela ne rend pas tous les services qui l’hébergent gratuits. L’offre gratuite d’OpenRouter a ses propres limites et conditions. **N’envoie pas de données personnelles, de secrets ou de code confidentiel** à ce point d’accès : sa fiche indique que l’usage est journalisé.
- C’est une autre façon d’utiliser un agent de code, pas une preuve que Nemotron remplace Claude Code. La démo permet de juger le résultat sur un petit projet que tu peux vérifier toi-même.

### Sources officielles

- [NVIDIA Research : fiche Nemotron 3 Ultra](https://research.nvidia.com/labs/nemotron/Nemotron-3-Ultra/)
- [OpenCode : installation](https://opencode.ai/docs/) · [Connexion des fournisseurs](https://opencode.ai/docs/providers/) · [Catalogue Console](https://opencode.ai/docs/console/models/)
- [OpenRouter : Nemotron 3 Ultra (free)](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) · [Limites API](https://openrouter.ai/docs/api_reference/limits)
