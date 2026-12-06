# Quelle IA pour ton ordi ? Le guide CARTE

Par **Mulango IA · Avancées technologiques**  
*Mise à jour : 6 décembre 2026*

Tu n’as pas besoin d’acheter une carte graphique pour essayer une IA locale. Commence par regarder la mémoire de ton ordinateur, choisis un modèle adapté et fais un premier essai dans LM Studio. Une fois le modèle et son moteur téléchargés, tu peux discuter avec lui sans connexion ni clé API.

## 1. Trouve ta mémoire sur Windows ou Mac

- **Windows, avec carte graphique dédiée :** appuie sur **Ctrl + Maj + Échap** pour ouvrir le Gestionnaire des tâches. Dans **Performances → GPU**, sélectionne ta carte dédiée. Lis le **total** indiqué sous **Mémoire GPU dédiée** : si tu vois `0,6 / 8,0 Go`, ta carte a **8 Go de VRAM**. Ne prends pas la « mémoire GPU partagée » pour de la VRAM dédiée.
- **Windows, sans carte dédiée :** regarde **Performances → Mémoire** pour connaître la RAM. Même si un GPU intégré apparaît, utilise la ligne « sans carte dédiée » comme point de départ.
- **Mac avec puce Apple :** ouvre ** → Réglages Système → Général → Informations**, puis lis **Puce** et **Mémoire**. Sur Apple Silicon, le processeur, le GPU et macOS utilisent la même mémoire : **16 Go unifiés ne valent pas 16 Go de VRAM dédiée**. Avec 16 Go, commence plutôt par Gemma 4 E4B. Avec 8 Go, commence par Gemma 4 E2B si tu veux essayer. [Aide Apple](https://support.apple.com/en-gb/guide/mac-help/mchlea7173f3/mac) · [Compatibilité LM Studio](https://lmstudio.ai/docs/app/system-requirements)

## 2. Les cinq modèles de la vidéo

| Ta configuration | Modèle à essayer | Si ça rame ou manque de mémoire |
| --- | --- | --- |
| **24 Go de VRAM ou plus** | [Qwen3.8 27B](https://lmstudio.ai/models/qwen/qwen3.8-27b) | Essaie Gemma 4 12B. |
| **16 Go de VRAM** | [Gemma 4 26B A4B](https://lmstudio.ai/models/google/gemma-4-26b-a4b) | C’est serré : si le modèle ne tient pas, prends Gemma 4 12B. |
| **12 Go de VRAM** | [Gemma 4 12B](https://lmstudio.ai/models/google/gemma-4-12b) | Essaie Qwen3.5 9B ou Gemma 4 E4B. |
| **8 Go de VRAM** | [Qwen3.5 9B](https://lmstudio.ai/models/qwen/qwen3.5-9b) | Essaie Gemma 4 E4B. |
| **Pas de GPU dédié** | [Gemma 4 E4B](https://lmstudio.ai/models/google/gemma-4-e4b), avec **16 Go de RAM** comme point de départ | Avec 8 Go de RAM ou sur une machine lente, tente le plus petit [Gemma 4 E2B](https://lmstudio.ai/models/gemma-4), sans garantie. |

Ce sont des **repères**, pas des minimums garantis. Sur Windows, commence par une version **GGUF en 4 bits** (par exemple **Q4_K_M** si elle est proposée). Sur Mac Apple Silicon, tu peux aussi prendre **MLX 4-bit** si la fiche du modèle en propose une. La version 4 bits réduit la taille des fichiers et l’usage de la mémoire par rapport à une version de plus haute précision. Le poids du téléchargement ne dit pas toute la mémoire nécessaire : l’application, le système et la conversation en consomment aussi. Même si le nom *26B A4B* indique environ 4 milliards de paramètres actifs à la fois, il faut tenir compte des poids de l’ensemble du modèle.

## 3. Installe LM Studio et lance ton premier chat

1. Vérifie [les prérequis](https://lmstudio.ai/docs/app/system-requirements), puis télécharge [LM Studio](https://lmstudio.ai/download) pour ton système. Sur Mac, la version officielle indiquée exige une puce Apple Silicon et macOS 14 ou plus récent. Les Mac Intel ne sont pas pris en charge.
2. Ouvre **Discover / Découvrir**, cherche le nom exact du modèle choisi et sélectionne un modèle **local** à télécharger, pas une offre **Cloud**. Vérifie la taille du fichier et l’espace libre du disque avant de lancer le téléchargement.
3. Dans **Chat**, sélectionne le modèle téléchargé dans le menu du haut pour le charger. Si LM Studio propose de télécharger un moteur compatible, fais-le pendant que tu es connecté.
4. Commence par du texte et un contexte de **2 048 à 4 096 tokens** si ce réglage est proposé. Le contexte est la quantité de texte que l’IA garde en vue pendant la conversation ; plus il est grand, plus il peut consommer de mémoire.

[Premiers pas dans LM Studio](https://lmstudio.ai/docs/app/basics) · [Télécharger un modèle](https://lmstudio.ai/docs/app/basics/download-model)

## 4. Vérifie que ton ordi suit

Essaie une consigne courte :

> Explique en trois phrases simples la différence entre RAM et VRAM, puis donne un exemple sur un PC portable.

Si le chargement échoue, ferme les applis gourmandes, réduis le contexte et recharge le modèle. Si la VRAM reste saturée, tu peux réduire le nombre de couches placées sur le GPU (**GPU offload**) quand le moteur le permet : une partie du travail passe alors sur le processeur et peut ralentir. Sans GPU dédié, commence sur CPU si l’accélération intégrée ne fonctionne pas. Si les réponses restent trop lentes, prends un modèle plus petit plutôt que d’insister.

## 5. Passe hors ligne

Une fois **LM Studio, le modèle et son moteur** prêts, coupe le Wi-Fi (et débranche l’Ethernet si besoin). Sans utiliser de modèle Cloud ni d’outil web, démarre un nouveau chat avec ton modèle local et envoie une nouvelle question. S’il répond, tu as confirmé que le chat tourne hors ligne. La recherche et le téléchargement de nouveaux modèles ou de moteurs nécessitent une connexion. [Documentation du mode hors ligne](https://lmstudio.ai/docs/app/offline)

Si tu veux savoir par quel modèle commencer, note ces trois infos : **ton système, ta RAM et ta VRAM dédiée**. Sur Mac Apple Silicon, donne la **puce** et la **mémoire unifiée**.
