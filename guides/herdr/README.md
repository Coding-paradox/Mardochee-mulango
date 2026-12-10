# 🐑 Herdr — Piloter une équipe d'agents IA

**Guide gratuit | Mulango IA — Avancées technologiques**  
Mot-clé Facebook : **BERGER** · Sources consultées le 10 décembre 2026.

## 1. Découvrir Herdr

Herdr est un environnement open source sous licence Apache 2.0 permettant de réunir plusieurs agents de développement dans des terminaux organisés. Il ne fournit pas lui-même les modèles IA : il coordonne les outils que vous installez et authentifiez.

- Site officiel : https://herdr.dev/
- Code source : https://github.com/herdrdev/herdr
- Application graphique : https://herdr.dev/ (Windows, macOS, Linux)
- Documentation du terminal Herdr TUI : https://herdr.dev/tui/docs/quick-start/

Les agents peuvent lancer des assistants, leur transmettre des missions et récupérer leurs réponses. Le logiciel Herdr est gratuit, mais les services IA utilisés peuvent avoir leurs propres quotas ou abonnements.

## 2. Installer Herdr

### Option A — Interface graphique (recommandée pour débuter)

Téléchargez l'application depuis https://herdr.dev/ et choisissez votre système. Installez-la en suivant les indications officielles.

### Option B — Herdr TUI dans le terminal

Sur macOS avec Homebrew :

```bash
brew install herdr
```

Sur Linux ou macOS, le dépôt officiel propose ce script :

```bash
curl -fsSL https://herdr.dev/install.sh -o herdr-install.sh
# Inspectez le script avant de l'exécuter.
sh herdr-install.sh
```

Sur Windows PowerShell :

```powershell
Invoke-WebRequest https://herdr.dev/install.ps1 -OutFile herdr-install.ps1
Get-Content .\herdr-install.ps1
# Après vérification du contenu :
powershell -ExecutionPolicy Bypass -File .\herdr-install.ps1
```

Le contournement de la politique d'exécution est limité au processus lancé. N'affaiblissez pas durablement les protections de votre machine. En cas de blocage, privilégiez les binaires officiels ou l'application graphique.

## 3. Démarrer avec Claude Code et Codex

Installez et authentifiez séparément vos agents en suivant leurs documentations officielles :
- Claude Code : https://code.claude.com/docs/
- Codex : https://developers.openai.com/codex/

Ouvrez un dossier de test, puis lancez :

```bash
herdr
```

Dans un volet, tapez `claude`. Créez un deuxième volet et tapez `codex`. Les commandes doivent déjà être disponibles sur votre machine.

Dans la TUI, Ctrl+B puis V divise horizontalement l'espace en deux volets côte à côte ; Ctrl+B puis la touche moins crée un volet en dessous. Ctrl+B puis Q détache le client ; relancez `herdr` pour revenir à la session.

## 4. Donner à un agent la capacité de piloter Herdr

Si Node.js et npx sont disponibles :

```bash
npx skills add herdrdev/herdr --skill herdr -g
```

Pour une installation limitée au projet, retirez `-g`. Inspectez le Skill officiel avant installation : https://github.com/herdrdev/herdr/tree/master/skills/herdr

La commande `herdr --skill` affiche la référence adaptée à la version installée. Démarrez votre agent dans un volet Herdr. Le Skill prévoit de vérifier que `HERDR_ENV=1` avant de piloter la session.

Documentation : https://herdr.dev/tui/docs/agent-skill/

## 5. Première mission : constituer une équipe

Essayez ce prompt dans Claude Code, à l'intérieur de Herdr, sur un projet de test :

> Tu es le coordinateur de mon équipe. Utilise le Skill Herdr pour identifier les agents et outils disponibles. Lance jusqu'à quatre assistants uniquement s'ils sont installés et autorisés. Confie-leur des missions distinctes : analyse des besoins, proposition d'architecture, revue de sécurité et plan de tests. Travaille en lecture seule. Ne modifie aucun fichier, ne déploie rien et n'installe aucun logiciel sans mon accord. Récupère les résultats et produis une synthèse avec les divergences et les points à vérifier. Fixe un budget et une durée maximum de trois minutes ; signale les tâches inachevées.

Commencez avec deux agents si votre machine ou vos quotas sont limités. Les quatre agents de la démonstration vidéo ne sont pas une configuration obligatoire. La disponibilité de Grok et d'Antigravity dépend des interfaces et installations compatibles.

## 6. Exemple concret : création d'une application

| Rôle | Mission |
|---|---|
| Coordinateur | Répartir les tâches et consolider |
| Architecte | Concevoir les composants et les interfaces |
| Développeur | Implémenter une tâche isolée après validation |
| Testeur | Écrire et exécuter les tests autorisés |
| Auditeur | Examiner les risques et les changements |

Pour les modifications simultanées, utilisez des branches ou worktrees distincts. Vérifiez les diffs et les tests avant de fusionner.

## 7. Travailler sur plusieurs ordinateurs

Herdr permet de connecter des machines accessibles par SSH. Configurez et testez d'abord votre propre accès SSH, utilisez des clés protégées et limitez les droits. Consultez la rubrique Connecting machines de la documentation TUI. Ne partagez ni clés privées ni mots de passe avec les agents.

## 8. Sécurité et limites

- N'autorisez pas automatiquement les commandes destructrices, achats ou déploiements.
- Ne donnez pas accès aux secrets de production ou aux fichiers personnels inutiles.
- Surveillez les coûts et quotas de chaque agent.
- Une réponse générée par plusieurs IA peut rester incorrecte : vérifiez les résultats.
- Détacher une session ne signifie pas que les processus survivront à l'arrêt de la machine ; la restauration dépend des agents et de la version.
- Ce guide est pédagogique : les installations et commandes n'ont pas été exécutées sur votre ordinateur.

## Sources et liens utiles

- https://herdr.dev/
- https://github.com/herdrdev/herdr
- https://herdr.dev/tui/docs/quick-start/
- https://herdr.dev/tui/docs/agent-skill/
- https://github.com/herdrdev/herdr/blob/master/LICENSE

---

**Avancées technologiques — Mulango IA**  
Abonnez-vous pour découvrir les prochains guides sur les agents IA, le développement et l'automatisation.
