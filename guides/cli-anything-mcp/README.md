# 🔌 Guide gratuit — Installer CLI-Anything et l'utiliser avec Claude Code

**Avancées technologiques • Mulango IA • 30 novembre 2026**

Tu as commenté **MCP** sous notre vidéo ? Voici le tutoriel promis ! 🎁

## Ce que montre la vidéo

La vidéo présente **CLI-Anything**, un projet open source du laboratoire HKUDS. Il aide un agent de programmation tel que **Claude Code** à fabriquer une **interface de ligne de commande (CLI)** pour un logiciel à partir de son code source, puis à la tester et à la documenter. Il propose aussi **CLI-Hub** pour trouver et installer des interfaces déjà développées.

⚠️ **Important : CLI-Anything n'est pas un « remplaçant universel des MCP ».** Un **MCP** est un protocole par lequel des applications fournissent outils et contexte à des modèles ; **une CLI** est un programme piloté par des commandes. Ce sont deux approches complémentaires. La vidéo utilise une formule accrocheuse ; dans ce guide, on explique la technique avec précision.

**Sources officielles :**
- Projet : https://github.com/HKUDS/CLI-Anything
- Documentation de Claude Code : https://code.claude.com/docs
- Registre CLI-Hub : https://clianything.cc/

## Méthode A — Installer le plugin CLI-Anything dans Claude Code

**Pour débuter, c'est la méthode recommandée.**

### Prérequis

1. **Claude Code** installé et connecté à un compte disposant de l'accès nécessaire. Vérifie la documentation officielle d'installation.
2. **Git** installé.
3. Pour **Windows**, installe **Git for Windows** et assure-toi que Git Bash fonctionne, ou utilise **WSL**. Le projet avertit que certaines commandes s'appuient sur `bash` et `cygpath`.
4. Un **éditeur** de code comme VS Code est pratique, mais n'est pas obligatoire.
5. Un **projet local de test** ou un dépôt GitHub de logiciel open source dont tu peux consulter le code. Pour une première expérience, travaille sur une copie et sauvegarde tes données.

### Étape 1 : ouvrir Claude Code

Ouvre un terminal, par exemple dans **VS Code**, et démarre Claude Code :

```powershell
claude
```

Les commandes qui suivent commencent par `/` : **elles se saisissent dans la conversation interactive de Claude Code**, pas directement dans l'invite PowerShell.

### Étape 2 : enregistrer le marketplace du plugin

Dans **Claude Code**, saisis :

```text
/plugin marketplace add HKUDS/CLI-Anything
```

### Étape 3 : installer CLI-Anything

Toujours dans **Claude Code** :

```text
/plugin install cli-anything
```

Vérifie ensuite :

```text
/help cli-anything
```

Si la commande n'apparaît pas, recharge les plugins :

```text
/reload-plugins
```

La disponibilité et la syntaxe peuvent dépendre de la version de Claude Code.

### Étape 4 : utiliser CLI-Anything sur un projet

Dans une session Claude Code ouverte **dans le dossier du logiciel cible**, demande par exemple :

```text
/cli-anything ./mon-logiciel
```

**Remplace `./mon-logiciel` par le chemin réel du code source**. Le dépôt officiel donne l'exemple `/cli-anything ./gimp` depuis un répertoire où le code source de GIMP est présent.

Sur certaines anciennes versions, la syntaxe de repli est :

```text
/cli-anything:cli-anything ./mon-logiciel
```

Le processus vise à analyser le code, concevoir des commandes, générer un CLI, écrire des tests et documenter ce qui a été produit. **Cela ne garantit pas que tout logiciel, tout système ou toute application fermée sera compatible.**

### Étape 5 : tester avant d'utiliser

Regarde les fichiers générés, lis les instructions d'installation spécifiques au logiciel et exécute les tests de l'outil généré. Exemple **uniquement si le résultat possède la structure indiquée** :

```bash
cd mon-logiciel/agent-harness
python -m pip install -e .
```

Ensuite, exécute `--help` sur le nom réel de l'exécutable généré. Pour GIMP, le dépôt officiel illustre le programme `cli-anything-gimp --help`.

**Ne donne pas immédiatement à un agent l'accès à tes fichiers personnels ou à des commandes destructrices.**

## Méthode B — Installer CLI-Hub, sans générer de CLI

Si tu veux **installer un outil déjà prêt** plutôt que demander à Claude d'en créer un :

Dans **PowerShell / terminal** :

```powershell
python -m pip install --upgrade cli-anything-hub
```

Puis :

```powershell
cli-hub list
cli-hub search image
cli-hub info gimp
```

Après avoir vérifié les informations d'un paquet et ses dépendances :

```powershell
cli-hub install gimp
```

Pour le gérer ensuite :

```powershell
cli-hub update gimp
cli-hub uninstall gimp
```

⚠️ Un outil CLI peut exiger que **le logiciel sous-jacent** (GIMP, Blender, etc.) soit déjà installé. Consulte toujours la fiche du paquet.

## Méthode C — Pour les utilisateurs de Codex (optionnelle)

CLI-Anything propose aussi une intégration à **Codex**. Sur **Windows PowerShell**, avec Git installé :

```powershell
git clone https://github.com/HKUDS/CLI-Anything.git
.\CLI-Anything\codex-skill\scripts\install.ps1
```

Redémarre Codex pour qu'il découvre le skill. Dans Codex, tu peux ensuite demander en langage naturel :

> Utilise CLI-Anything pour créer une interface en ligne de commande pour le projet situé dans mon dossier de test. Analyse les dépendances, explique les risques et ne modifie pas mes fichiers sans validation.

Cette intégration est indiquée comme **expérimentale** par le projet. N'exécute pas de script récupéré sur Internet sans en consulter préalablement le contenu.

## Questions fréquentes

**Est-ce un MCP ?**  
Non. CLI-Anything fabrique ou propose des **interfaces en ligne de commande**. MCP est un protocole distinct. Un agent peut utiliser l'un, l'autre, ou les deux.

**Est-ce gratuit ?**  
Le code de CLI-Anything est open source ; **Claude Code, les modèles d'IA, certains logiciels et les API associées peuvent entraîner des coûts ou demander des abonnements**.

**Ça marche sur Windows ?**  
Plusieurs étapes sont possibles sous Windows, mais le dépôt recommande Git for Windows (Git Bash) ou WSL pour la compatibilité des scripts.

**La vidéo parle de lunettes connectées : est-ce garanti ?**  
Non : ce cas illustre un scénario possible. La réussite dépend du logiciel, de son code, de ses interfaces et des autorisations disponibles.

**Pourquoi une application ne marche pas ?**  
Les erreurs courantes sont : absence du code source, dépendances système manquantes, permissions insuffisantes, CLI générée incomplète ou interface graphique sans API exploitable.

## Vérification finale

- [ ] Claude Code fonctionne.
- [ ] Marketplace et plugin CLI-Anything sont enregistrés.
- [ ] `/help cli-anything` affiche une aide.
- [ ] J'ai choisi un **projet de test**.
- [ ] J'ai vérifié le contenu de la CLI produite et son `--help`.
- [ ] Aucun accès risqué n'a été accordé sans nécessité.
- [ ] Je sais différencier **CLI-Anything**, **CLI-Hub** et **MCP**.

---

**Abonne-toi à [Avancées technologiques](https://www.facebook.com/) pour d'autres découvertes !**

*Guide pédagogique indépendant rédigé pour les abonnés d'Avancées technologiques, sans affiliation avec HKUDS, Anthropic ou Meta. Mise à jour : 30 novembre 2026.*
