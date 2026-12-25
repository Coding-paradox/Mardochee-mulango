# ⚽ MATCH : analyse ton match de quartier avec l'IA

**Par Avancées technologiques (MARILTECH)** · Vérifié le 25 décembre 2026

Tu filmes un match, tu donnes un court extrait à l'IA, et tu obtiens une carte vue du ciel avec des chiffres : possession, passes, duels.

> ⚠️ **À lire d'abord.** Ces chiffres sont des **estimations**. L'IA ne compte que ce que la caméra voit. Ne juge jamais un joueur sur ces seuls chiffres.

## 🟢 Méthode 1 : la plus simple (avec un téléphone)

1. Filme le match (conseils plus bas).
2. Coupe un extrait de **10 à 30 secondes** où tout le jeu est visible.
3. Envoie la vidéo à une IA qui accepte la vidéo, comme ChatGPT avec **GPT-6.3 Astra** (selon ton forfait).
4. Colle ce texte :

```text
Voici un extrait vidéo d'un match de football amateur. Tu es mon analyste vidéo.

Équipe A : maillot [rouge]. Équipe B : maillot [blanc]. L'équipe A attaque vers la [droite].
Joueur à suivre : [numéro 10, maillot rouge].

1. Décris d'abord ce que tu vois : nombre de joueurs visibles, arbitre, ballon, zone du terrain. Dis ce qui est flou ou hors de l'image.
2. Compte, avec l'instant de chaque action (minute:seconde) :
   - les passes réussies et ratées de chaque équipe ;
   - les duels gagnés ;
   - les récupérations ;
   - le temps de possession de chaque équipe.
3. Dessine une carte simple du terrain vue du dessus, avec la position des joueurs à 3 moments clés.
4. Pour le joueur à suivre : 2 points forts, 2 choses à travailler, et un exercice pour chacune.
5. Pour chaque chiffre, indique ton niveau de confiance : fort, moyen ou faible.

N'invente rien. Si tu n'es pas sûr, écris « non visible ».
```

5. **Vérifie** en regardant la vidéo : recompte toi-même les passes sur l'extrait.

## 💻 Méthode 2 : la carte animée (avec un ordinateur)

[Pitch-Replay](https://github.com/Sujar-Henry/pitch-replay) est un outil gratuit et open source (licence MIT), créé par Sujar Henry. Il te faut Git, [uv](https://docs.astral.sh/uv/getting-started/installation/) et un terminal.

**Installer et voir la démo**

```sh
git clone https://github.com/Sujar-Henry/pitch-replay.git
cd pitch-replay
uv venv --python 3.12
uv pip install -e ".[dev]"
uv run --no-editable pitch-replay demo --offline
```

✅ Nous avons lancé cette démo hors ligne le 25 décembre 2026 : elle marche, avec des joueurs fictifs. **Nous n'avons pas testé** l'extraction à partir d'une vraie vidéo.

**Analyser ta vidéo**

```sh
uv pip install -e ".[dev,extract]"
uv run --no-editable --extra extract pitch-replay calibrate MON_MATCH.mp4 -o build/calibration.json
uv run --no-editable --extra extract pitch-replay extract MON_MATCH.mp4 -o build/tracking --calibration build/calibration.json
uv run --no-editable pitch-replay view build/tracking
uv run --no-editable pitch-replay stats build/tracking
```

L'étape `calibrate` te demande de placer des repères du terrain (lignes, coins). **Sans lignes visibles, le résultat sera mauvais.**

💡 Bloqué ? Ouvre le dossier avec un assistant de code (Codex, Claude Code) et demande-lui de lire le README et de t'aider étape par étape.

## 🎥 Bien filmer ton match

1. Place-toi **en hauteur**, au niveau de la ligne du milieu : tribune, mur, toit, escabeau stable.
2. Tiens le téléphone **à l'horizontale**, sur un trépied.
3. Filme **large** : le plus de joueurs et de lignes possible.
4. **Ne zoome pas** et bouge lentement.
5. Deux couleurs de maillots bien différentes (chasubles si besoin).
6. Retrace les lignes à la chaux avant le match.
7. Demande l'accord des joueurs. Pour les **mineurs**, demande celui des parents avant de filmer et de publier.

## ⚖️ Ce qu'il faut savoir

- Un joueur **hors de l'image** n'est pas mesuré.
- La documentation de Pitch-Replay le dit : la possession et les passes sont calculées de façon approximative, à partir du joueur le plus proche du ballon.
- L'outil ne reconnaît ni le nom des joueurs, ni le hors-jeu.
- 10 secondes ne résument pas un match.
- Ces chiffres aident un entraîneur. Ils ne le remplacent pas.

## 🔎 D'où vient cette histoire ?

Le 13 décembre 2026, l'Espagnol Joaquín Martínez a publié sur X une démonstration avec Pitch-Replay et GPT-6.3 Astra : 10 secondes de vidéo, puis la possession (72 % contre 28 %), les duels, les passes et la position de chaque joueur, de l'arbitre et du ballon.

## 📚 Sources

- [Démonstration de Joaquín Martínez sur X](https://x.com/JoaMarrod1/status/2132161164578632078)
- [Pitch-Replay sur GitHub](https://github.com/Sujar-Henry/pitch-replay)
- [Gamecode : ce que GPT-6.3 Astra ne voit pas au football](https://www.gamecode.ai/insights/articles/gpt-6-3-astra-video-analysis-football/)

---

🔔 Abonne-toi à **Avancées technologiques** pour la suite.
