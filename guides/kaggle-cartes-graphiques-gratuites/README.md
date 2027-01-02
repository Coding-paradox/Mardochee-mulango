# 💻 KAGGLE : deux cartes graphiques gratuites dans ton navigateur

**Par Avancées technologiques** · 2 janvier 2027

**Kaggle** est un site de Google. Il te prête une machine à distance avec deux cartes graphiques NVIDIA T4. Ton ordinateur ne fait que l'affichage : même un vieux PC suffit.

## ✅ Ce qu'il te faut

- Un ordinateur avec un navigateur et Internet
- Un compte Kaggle gratuit
- Un numéro de téléphone pour recevoir un code

Aucune carte bancaire n'est demandée.

## 👣 Allumer ta première machine

1. Va sur https://www.kaggle.com et crée ton compte.
2. Clique sur ta photo de profil, puis **Settings → Phone verification**. Entre ton numéro, puis le code reçu.
3. Clique sur **Create → Notebook**.
4. Dans le notebook, ouvre **Settings → Accelerator** et choisis **GPU T4 x2**.
5. Active aussi **Internet** dans les options de la session si tu dois télécharger un modèle.
6. Vérifie que les cartes sont là. Écris ceci dans une cellule, puis lance-la :

```python
!nvidia-smi -L
```

Tu dois voir deux lignes « Tesla T4 ».

Les noms des menus peuvent changer un peu.

## 🎙️ Exemple : changer un audio en texte

Ajoute ton fichier avec **Add Input → Upload**, puis lance :

```python
!pip install -q openai-whisper
import whisper

modele = whisper.load_model("medium")
resultat = modele.transcribe("/kaggle/input/mon-dossier/mon-audio.mp3", language="fr")

with open("/kaggle/working/texte.txt", "w") as f:
    f.write(resultat["text"])
```

Remplace le chemin par celui de ton fichier. Le texte arrive dans `/kaggle/working`.

## ⏱️ Les limites

| | Cartes graphiques (GPU T4 x2) | Machine TPU v5e-8 |
|---|---|---|
| Mémoire de la machine | environ 29 Go | 330 Go annoncés par Kaggle |
| Mémoire des cartes | 2 × 16 Go | 8 puces de 16 Go |
| Par semaine | environ 30 h, parfois plus | environ 20 h |
| D'affilée | 12 h | 9 h |
| Vérification | téléphone | identité |

Tu peux garder jusqu'à **20 Go** de fichiers dans `/kaggle/working`. Clique sur **Save Version** pour les conserver.

**Attention à la confusion :** les 330 Go sont sur la machine TPU, pas sur celle des cartes graphiques. Il y a parfois une longue file d'attente, et beaucoup de programmes prévus pour les cartes graphiques ne marchent pas dessus sans modification.

## ⚠️ Bonnes habitudes

- **Arrête la session** quand tu as fini : elle consomme ton quota même si tu fermes l'onglet.
- **N'y mets pas de données privées** : papiers, mots de passe, fichiers de clients.
- Laisse ton notebook en **privé** s'il contient ton travail.
- Un seul compte par personne : c'est la règle de Kaggle.

Informations vérifiées le 2 janvier 2027 dans des guides récents qui citent la documentation de Kaggle. Ton quota exact est affiché dans tes réglages. Je n'ai pas exécuté ces étapes sur un compte Kaggle pour ce guide. La voix et les animations de la vidéo sont créées avec l'IA.
