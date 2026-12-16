# OpenUltron : installer un assistant vocal sur son PC

**Mulango IA · Avancées technologiques**  
**Mot-clé du Reel : ULTRON** · Sources vérifiées le **16 décembre 2026**.

OpenUltron est un projet open source indépendant, dérivé d’OpenJarvis. Il peut écouter le mot « Ultron », transcrire une demande et répondre à voix haute. Le parcours ci-dessous privilégie **Windows 10/11, Ollama en local et aucun compte connecté**. L’objectif : obtenir une première réponse vocale, puis vérifier ce qui fonctionne réellement sans Internet.

> **En bref :** le code est libre, mais ni la vitesse ni la gratuité d’un modèle en ligne ne sont garanties. Un mode hors ligne demande de télécharger les modèles et dépendances avant le test. La reconnaissance de ta voix n’est pas un verrou de sécurité.

## 1. Choisis le bon mode

| Mode | Ce qu’il faut | Où part la demande ? |
|---|---|---|
| **Local avec Ollama** : recommandé pour commencer | Ollama, un modèle adapté au PC, téléchargements initiaux | Le modèle tourne sur le PC si Ollama est bien sélectionné et qu’aucun service en ligne n’est activé. |
| **Cloud avec NVIDIA ou OpenRouter** : facultatif | Internet, une clé du fournisseur, configuration documentée | Le fournisseur peut recevoir le texte nécessaire à la réponse. Les offres gratuites ont des quotas et peuvent changer. |
| **Vocal hors ligne sur Windows** | Mode local, composants de reconnaissance déjà téléchargés et voix Windows en mode privé | L’objectif est de garder la transcription, le modèle et la synthèse sur le PC. Vérifie les trois avec le test hors ligne ci-dessous. |

**Carte NVIDIA obligatoire ?** Non pour les réponses textuelles locales : Ollama peut utiliser le processeur avec un petit modèle compatible, mais la vitesse dépend du matériel. Une clé NVIDIA pour un modèle hébergé n’implique pas que le calcul se fait sur ta carte graphique.

## 2. Prépare Windows

- Windows 10 (1809 ou plus récent) ou Windows 11 ; micro fonctionnel et casque conseillé.
- Installe [Git](https://git-scm.com/downloads), [uv](https://docs.astral.sh/uv/getting-started/installation/), [Node.js 22 ou plus récent](https://nodejs.org/en/download) et [Ollama](https://ollama.com/download/windows). Le projet utilise **Python 3.11 à 3.13** ; évite Python 3.14 pour cette procédure.
- Laisse de la place pour le dépôt, les dépendances et les modèles. Le guide Windows du projet mentionne **environ 5 Go** pour l’installation native ; prévois une marge en plus pour les modèles et caches. Commence avec un modèle léger plutôt que de tout télécharger.
- Ouvre **PowerShell en utilisateur normal**, sur ton propre PC. Ferme et rouvre le terminal après installation si une commande n’est pas reconnue.

```powershell
git --version
uv --version
node --version
npm.cmd --version
ollama --version
```

Si une commande échoue, corrige ce prérequis avant de continuer. Ne désactive pas l’antivirus pour installer le projet.

## 3. Installe OpenUltron depuis le dépôt officiel

Ce parcours manuel installe l’interface vocale sans inscrire de tâche de démarrage automatique. Ouvre PowerShell dans un dossier de travail sans données sensibles :

```powershell
git clone https://github.com/codeWithNitish01/OpenUltron.git
Set-Location OpenUltron
uv python install 3.12
uv sync --locked --python 3.12 --extra desktop --extra voice --extra ultron-desktop --extra browser
Set-Location frontend
npm.cmd ci
Set-Location ..
```

L’option `--locked` conserve les versions de dépendances du dépôt. Si elle échoue, vérifie la version de Python, le dossier courant et les [notes de version](https://github.com/codeWithNitish01/OpenUltron/releases) avant de changer les options. Le composant Rust en option n’est pas requis dans ce parcours vocal. Pour une autre méthode, suis la [documentation Windows native du projet](https://codewithnitish01.github.io/OpenUltron/getting-started/windows-native/).

## 4. Configure Ollama et teste d’abord le texte

Lance Ollama depuis le menu Démarrer. Dans PowerShell :

```powershell
ollama pull qwen3.5:2b
ollama list
```

Sur une **première installation**, depuis le dossier OpenUltron :

```powershell
uv run ultron init --engine ollama --no-download --no-analytics --force
uv run ultron doctor
uv run ultron ask "Réponds en français : combien font 12 + 8 ?"
```

**Déjà configuré ?** Ne relance pas l’initialisation avec `--force` sans sauvegarde : elle peut remplacer tes réglages. Vérifie le fichier `$HOME\.openjarvis\config.toml` et garde ton historique de configuration privé. Dans la configuration, le moteur doit être `ollama` et le modèle choisi doit apparaître dans `ollama list` (par exemple `qwen3.5:2b`). Évite de réutiliser une configuration cloud si tu veux tester le local.

**Résultat attendu :** une réponse contenant **20**. Ce test ne garantit pas que le micro ou la synthèse fonctionnent : on les vérifie à l’étape suivante.

## 5. Fais parler Ultron

**Option Windows :** depuis le dossier du projet, lance l’orbe :

```powershell
& .\.venv\Scripts\pythonw.exe -m ultron.ultron_desktop --open
```

**Option navigateur :** si tu préfères l’interface web, lance à la place :

```powershell
uv run ultron gui
```

Ouvre [http://localhost:5173/ultron](http://localhost:5173/ultron). Ce lien est local : il ne fonctionne que sur la machine qui lance Ultron.

1. Choisis le bon micro dans Windows et autorise le micro seulement pour l’interface que tu utilises.
2. Si l’interface propose l’enregistrement de la voix, suis les consignes dans un endroit calme. Teste ensuite le mot « Ultron » avec ta voix. N’utilise pas la reconnaissance du locuteur comme mot de passe ou comme contrôle d’accès.
3. Dis : **« Ultron, réponds en français : combien font douze plus huit ? »** Puis vérifie séparément la transcription et la réponse parlée.
4. Si l’orbe et le navigateur sont ouverts ensemble, laisse **un seul** micro actif pour le test. Pour écouter une réponse sans service de synthèse en ligne, cherche le réglage **Private voice** (« voix privée ») dans le menu de l’orbe sous Windows.

## 6. Prouve que le mode hors ligne fonctionne

1. Avec Internet, effectue un premier démarrage, attends les téléchargements du modèle et des composants vocaux, et valide un premier aller-retour.
2. Sélectionne **Ollama**, active la voix privée sous Windows et laisse les connecteurs externes désactivés. Coupe ensuite Wi-Fi ou Ethernet, sans fermer Ollama ni Ultron.
3. Pose par écrit une **nouvelle** question simple, puis teste le mot d’éveil et une seconde demande à voix haute. Attends une réponse audible.

Si le texte marche mais que la voix échoue, vérifie le micro, les modèles de transcription et le moteur de synthèse. Si une fonction Web, d’agenda distant ou de messagerie échoue sans réseau, c’est attendu : **le modèle local ne rend pas Internet disponible hors ligne**.

## 7. Bons réglages et dépannage

| Symptôme | Vérifie d’abord |
|---|---|
| Ollama introuvable ou modèle absent | Relance Ollama et contrôle `ollama list`. En cas de modèle manquant, refais le téléchargement officiel. |
| L’interface web ne charge pas | Laisse `uv run ultron gui` ouvert, vérifie qu’il n’affiche pas d’erreur et utilise exactement `localhost:5173/ultron`. |
| L’orbe ne réagit pas | Teste ton micro dans les paramètres Windows, ferme le micro de l’autre interface, puis consulte `$HOME\.openjarvis\desktop.log`. |
| Tu veux contrôler le serveur séparément | Depuis le dossier du dépôt, lance `uv run ultron serve --host 127.0.0.1 --port 8000` ; dans un autre terminal, lance `Invoke-RestMethod http://127.0.0.1:8000/health`. Arrête ce serveur avant de relancer une autre instance. |
| Réponse lente | La première requête charge le modèle en mémoire. Reste sur un petit modèle, ferme les applications lourdes et teste à nouveau. |
| Français mal reconnu | Vérifie d’abord la transcription avec une phrase courte et un micro proche. Si le texte est bon mais la voix peu naturelle, vérifie la langue de la voix Windows installée. |

**Garde la main.** Ne publie pas les ports locaux sur Internet. Commence sans accès à tes mails, à ton écran ou à tes dossiers personnels. Si tu explores un jour les actions sur le PC, fais-le sur un compte de test avec des fichiers fictifs, sans exécution de commandes arbitraires, et valide toi-même les actions sensibles. Même en local, le modèle peut se tromper. N’ajoute jamais de clé API à GitHub, à une capture d’écran ou dans un commentaire.

**Si tu choisis le cloud plus tard :** utilise la [section OmniRoute du guide officiel](https://codewithnitish01.github.io/OpenUltron/getting-started/voice-assistant/#4-optional-configure-omniroute-free-cloud-routing). Garde les clés hors du dépôt, vérifie les quotas de ton fournisseur et commence par une requête fictive. Tu n’as rien à connecter pour le parcours local de ce guide.

## Sources officielles

- [OpenUltron : dépôt, fonctionnalités et crédits](https://github.com/codeWithNitish01/OpenUltron)
- [Réglage de l’assistant vocal](https://codewithnitish01.github.io/OpenUltron/getting-started/voice-assistant/)
- [Fonctionnement du micro et de la voix privée](https://codewithnitish01.github.io/OpenUltron/api-reference/ultron/ultron_desktop/)
- [Accès système et limites](https://codewithnitish01.github.io/OpenUltron/user-guide/system-access/)
- [OpenJarvis : projet d’origine](https://github.com/open-jarvis/OpenJarvis)

*Ce guide documente le parcours officiel et ses vérifications. Il ne garantit pas le fonctionnement sur tous les PC.*
