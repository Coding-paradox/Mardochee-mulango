# 🗽 Guide gratuit — Garder ton IA sur ton PC (plan LIBERTÉ)

**Avancées technologiques • Mulango IA • 15 décembre 2026**

Tu as commenté **LIBERTÉ** sous notre vidéo ? Voici le plan complet, pas à pas. 🎁

## Ce qui se passe vraiment

Le **9 décembre 2026**, deux élus américains, **Josh Gottheimer** (démocrate, New Jersey) et **John Moolenaar** (républicain, Michigan), ont déposé le **TRACE Act** (H.R. 11301) à la Chambre des représentants.

- Le texte demanderait aux plateformes comme **Hugging Face** et **GitHub** de **vérifier l'identité** des personnes qui téléversent ou téléchargent certains **modèles d'IA puissants**, agents et outils de piratage, en particulier ceux venus de **pays considérés comme adversaires, dont la Chine**.
- Amendes prévues dans le texte : jusqu'à **50 000 $** pour les plateformes et **10 000 $** pour les utilisateurs.
- ⚠️ **Ce n'est PAS une loi.** Le texte doit encore passer en commission et être voté. **Aujourd'hui, rien ne change** pour toi.

Ce guide ne sert pas à contourner une loi : il t'apprend à **installer légalement une IA sur ton propre ordinateur**, ce qui est utile de toute façon (confidentialité, pas d'abonnement, fonctionne sans internet).

**Sources :**
- Communiqué des élus et texte du projet (PDF) : https://d12t4t5x3vyizu.cloudfront.net/gottheimer.house.gov/uploads/2026/12/TRACE_Act_xml.pdf
- Résumé : https://ai-tldr.dev/releases/us-house-trace-act-open-weight-kyc/
- Android Headlines : https://www.androidheadlines.com/2026/12/open-source-ai-models-real-name-id-checks-bill.html

---

## Étape 0 — Vérifie ce que ton PC peut faire tourner (2 minutes)

👉 **https://canirun.ai**

Ouvre le site dans ton navigateur : il détecte ton processeur, ta mémoire (RAM) et ta carte graphique, puis te dit quels modèles ton PC peut faire tourner. **Pas d'installation, pas de compte.**

Repère approximatif :

| Ton PC | Ce qui tourne bien |
|---|---|
| 8 Go de RAM, pas de carte graphique | petits modèles (1 à 4 milliards de paramètres) |
| 16 Go de RAM ou carte graphique 6–8 Go | modèles de 7 à 9 milliards |
| 32 Go de RAM ou carte graphique 12 Go et + | modèles de 12 à 30 milliards |

## Étape 1 — Installer Ollama (l'IA sur ton PC)

👉 **https://ollama.com/download**

1. Télécharge l'installateur pour **Windows** (ou macOS / Linux) et lance-le.
2. Ouvre **PowerShell** (touche Windows → tape « PowerShell »).
3. Télécharge et lance un premier modèle. Choisis selon l'étape 0 :

```powershell
# PC modeste (8 Go de RAM)
ollama run llama3.2

# PC correct (16 Go de RAM)
ollama run qwen3:8b
```

4. Pose ta question directement dans la fenêtre. Pour quitter : `/bye`.
5. Pour voir les modèles téléchargés : `ollama list`.

✅ **Une fois téléchargé, le modèle est sur ton disque** : il fonctionne **sans internet** et personne ne peut te le retirer.

💡 Liste des modèles disponibles : https://ollama.com/library

## Étape 2 — Wikipédia hors ligne avec Kiwix

👉 **https://kiwix.org** (application) et **https://library.kiwix.org** (contenus)

1. Installe **Kiwix** pour Windows, Android ou macOS.
2. Dans la bibliothèque, cherche **Wikipédia → Français**.
3. Choisis une version :
   - **sans images** (« nopic ») : plus légère, idéale pour commencer ;
   - **complète avec images** (« maxi ») : beaucoup plus lourde, prévois plusieurs dizaines de Go.
4. Tout Wikipédia en français tient dans **un seul fichier `.zim`**, lisible sans connexion.

📊 **Pourquoi c'est utile pour ton IA :** dans un test publié par *Blog Nouvelles Technologies*, un petit modèle local relié à Wikipédia hors ligne est passé de **4 à 11 bonnes réponses sur 13**, presque sans inventer.
Source : https://www.blog-nouvelles-technologies.fr/393500/ameliorer-ia-locale-wikipedia-hors-ligne-kiwix/

## Étape 3 — Une belle interface + la recherche web du jour

Ton modèle s'arrête à la date de son entraînement. Ces outils lui permettent de **lire le web du jour** quand tu es connecté.

### Option A — AnythingLLM (le plus simple)

👉 **https://anythingllm.com/desktop**

1. Télécharge **AnythingLLM Desktop** et installe-le.
2. Au démarrage, choisis **Ollama** comme fournisseur de modèle et sélectionne ton modèle.
3. Active l'agent de **navigation web** dans les paramètres pour qu'il puisse chercher sur internet.

### Option B — Open WebUI (interface style ChatGPT)

👉 **https://openwebui.com** · documentation : https://docs.openwebui.com

Avec **Python 3.11** installé :

```powershell
pip install open-webui
open-webui serve
```

Puis ouvre **http://localhost:8080** dans ton navigateur. Open WebUI détecte Ollama automatiquement.
Pour la recherche web : **Paramètres administrateur → Recherche web** → active-la et choisis un moteur.

## Plan B — ModelScope

👉 **https://modelscope.cn**

**ModelScope** est la plateforme chinoise équivalente à Hugging Face. On y trouve aussi de grands modèles ouverts (**Qwen**, **Llama**, **Gemma**, **Mistral**…). C'est une **source alternative** pour télécharger des poids de modèles, au cas où l'accès à une plateforme changerait un jour.

⚠️ Télécharge uniquement depuis des comptes officiels et vérifie la licence de chaque modèle.

---

## Questions fréquentes

**C'est légal ?**
Oui. Installer et utiliser une IA open source sur ton PC est légal. Le TRACE Act n'est qu'un **projet**, et il viserait les **plateformes américaines**, pas ton ordinateur.

**C'est gratuit ?**
Ollama, Kiwix, Open WebUI, AnythingLLM et les modèles cités sont gratuits. Il te faut seulement de l'espace disque et un PC assez puissant.

**Mon PC est lent, ça marche quand même ?**
Oui, avec un petit modèle (`llama3.2`). Les réponses seront plus lentes et moins précises qu'un gros modèle en ligne.

**Est-ce que mes données partent sur internet ?**
Non : avec Ollama, tes conversations restent sur ton PC. Seule la recherche web (étape 3), quand tu l'actives, envoie tes requêtes à un moteur de recherche.

## Vérification finale

- [ ] J'ai testé mon PC sur canirun.ai.
- [ ] Ollama est installé et `ollama list` affiche mon modèle.
- [ ] Mon modèle répond **même avec le Wi-Fi coupé**.
- [ ] Kiwix + Wikipédia français est téléchargé.
- [ ] (Option) AnythingLLM ou Open WebUI est installé.
- [ ] Je connais le plan B : ModelScope.

---

**Abonne-toi à [Avancées technologiques](https://www.facebook.com/) : une actu IA et une astuce chaque jour !**

*Guide pédagogique indépendant rédigé pour les abonnés d'Avancées technologiques, sans affiliation avec Ollama, Kiwix, Open WebUI, AnythingLLM, ModelScope ou Meta. Les scènes 3D de la vidéo sont des illustrations. Mise à jour : 15 décembre 2026.*
