# MOTION — Créer des vidéos animées avec Claude Code et HyperFrames

**Mulango IA — Avancées technologiques | Guide gratuit en français**

## Le principe
Claude Code écrit des compositions HTML, CSS et JavaScript. HyperFrames, projet open source de HeyGen, capture les images de la composition et les encode en MP4. Le rendu local ne nécessite pas de générateur de clips vidéo par IA. L'assistant de programmation peut néanmoins avoir un coût, ainsi que les éventuels services externes de voix, d'images ou de rendu distant.

## Prérequis
- Claude Code : https://code.claude.com/docs/ (accès selon votre abonnement ou facturation API).
- Node.js 22.19 ou ultérieur : https://nodejs.org/
- FFmpeg : https://ffmpeg.org/download.html
- Un ordinateur capable de faire tourner Chromium, suffisamment d'espace disque et des médias dont vous détenez les droits.
- HyperFrames : https://github.com/heygen-com/hyperframes

Dans le terminal de VS Code, vérifiez :
```bash
node --version
npm --version
ffmpeg -version
ffprobe -version
claude --version
```

Sous Windows, installez les programmes manquants depuis leurs sites officiels et vérifiez leur présence dans PATH. Fermez et rouvrez le terminal après installation.

## Installation
Dans un dossier de travail :
```bash
npx hyperframes init ma-video
cd ma-video
npx skills add heygen-com/hyperframes
npx hyperframes doctor
```
Sélectionnez les compétences principales (Core Skills) et Claude Code dans l'installateur si demandé. Inspectez les instructions tierces avant de les autoriser. Le générateur de projet peut déjà installer des compétences manquantes : évitez les doublons. Si le navigateur de rendu manque, suivez les indications de doctor ; la commande documentée est :
```bash
npx hyperframes browser ensure
```
Lancez ensuite `claude` depuis le dossier du projet.

## La méthode en cinq étapes

### 1. L'idée en une phrase
Exemple : « Explique en 48 secondes pourquoi les sauvegardes sont indispensables. » Fixez le public, le format vertical 1080 × 1920, la durée, le style et le message final.

### 2. Les sources
Demandez à Claude de rechercher et vérifier les chiffres, avec URL et date. Si aucun outil de recherche n'est disponible, fournissez vos sources. Écartez les statistiques non vérifiées. Séparez les illustrations des preuves documentaires.

### 3. Le code
Demandez à Claude de lire les compétences HyperFrames installées et de créer la composition dans le projet existant : HTML, styles, timeline, transitions, sous-titres et ressources locales. Fournissez votre narration enregistrée, vos images autorisées et une musique utilisable commercialement. Demandez une synchronisation sur la durée réelle de l'audio, sans inventer de minutage.

### 4. La vérification visuelle
```bash
npx hyperframes lint .
npx hyperframes preview
```
Ouvrez l'aperçu dans le navigateur. Demandez à Claude d'inspecter des images aux changements de scènes avec les outils de capture disponibles dans sa version. Vérifiez vous-même la lisibilité sur téléphone, les débordements, les transitions, la prononciation et le mixage. Corrigez les erreurs avant le rendu. Si Claude ne dispose pas d'un outil de vision ou de capture, ne supposez pas qu'il a inspecté les images.

### 5. Le rendu MP4
Depuis le dossier du projet, dans un autre terminal si l'aperçu est encore actif :
```bash
npx hyperframes render -o video.mp4
ffprobe -v error -show_format -show_streams video.mp4
```
Lisez le MP4 final avant publication. La vitesse dépend de la machine, de la résolution et des effets.

## Prompt complet à copier dans Claude Code

> Utilise les compétences HyperFrames installées dans ce projet. Crée un Reel éducatif en français de 45 à 50 secondes, vertical 1080 × 1920, sur le thème : pourquoi les sauvegardes sont indispensables. Commence par une accroche forte. Vérifie les faits et indique leurs sources dans un fichier sources.md ; n'invente aucun chiffre. Propose un découpage narratif, puis réalise les scènes HTML/CSS/JS compatibles avec la version installée de HyperFrames. Utilise une typographie lisible, des animations fluides et des transitions cohérentes. Intègre uniquement mes médias autorisés et ma narration si fournie ; ne fabrique pas une voix à mon insu. Place la musique sous la voix. Affiche @avanceestechnologiques et termine par un appel à s'abonner. Vérifie les images des scènes, corrige les chevauchements, lance les contrôles du projet et produis video.mp4 avec le rendu local. Ne publie rien en ligne et ne souscris à aucun service payant sans mon accord. Signale tout contrôle impossible à réaliser.

## Dépannage
- Node trop ancien : installez une version compatible et contrôlez PATH.
- FFmpeg introuvable : installez-le et relancez le terminal.
- Échec de Chromium : utilisez doctor et les indications officielles pour installer le navigateur requis.
- Rendu lent : commencez avec une composition courte et simple ; consultez les options de votre version via `npx hyperframes render --help`.
- Texte coupé : réduisez la densité des textes et vérifiez les zones couvertes par l'interface des Reels.
- Audio absent : vérifiez les chemins des fichiers et leur présence dans le projet.

## Liens officiels
- https://github.com/heygen-com/hyperframes
- https://hyperframes.heygen.com/
- https://github.com/heygen-com/hyperframes/blob/main/packages/cli/README.md
- https://help.heygen.com/en/articles/15001510-hyperframes-x-heygen
- https://code.claude.com/docs/

Guide fondé sur la documentation consultée le 11 décembre 2026. Les commandes n'ont pas été exécutées sur votre ordinateur. Le rendu local évite les crédits de génération vidéo par clip, mais n'élimine pas tous les coûts possibles.

**Avancées technologiques — Mulango IA**
