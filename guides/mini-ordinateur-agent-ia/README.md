# 🤖 MINI : ton assistant IA dans un mini-ordinateur

**Par Avancées technologiques** · 2 janvier 2027

**OpenClaw** est un assistant IA gratuit, au code ouvert (licence MIT). Installé sur un Raspberry Pi 5, il reste allumé jour et nuit et tu lui parles depuis Telegram.

## ✅ Ce qu'il te faut

- Un **Raspberry Pi 5**, avec 4 ou 8 Go de mémoire (un Pi 4 avec 4 Go marche aussi)
- L'**alimentation officielle** : une alimentation trop faible provoque des pannes
- Une **carte microSD** de 16 Go ou plus
- Une connexion Internet, par câble ou en Wi-Fi
- Un ordinateur pour la préparation
- Un accès à un **modèle d'IA**, souvent payant

## 👣 Les 5 étapes

### 1. La carte
Prends un Raspberry Pi 5. Au repos, il consomme environ 3 W. Le Pi Zero 2 W n'a pas assez de mémoire.

### 2. Le système
Avec **Raspberry Pi Imager**, choisis **Raspberry Pi OS Lite (64-bit)**. La version 32 bits ne marche pas. Dans les réglages, donne un nom à la machine, crée un utilisateur avec un bon mot de passe, **active SSH** et ajoute ton Wi-Fi si tu n'as pas de câble.

### 3. Les branchements
Insère la carte, branche le réseau puis le courant. Attends une ou deux minutes.

### 4. L'installation
Depuis ton PC :

```bash
ssh ton-nom@nom-de-la-machine
sudo apt update && sudo apt upgrade -y
curl -fsSL https://openclaw.ai/install.sh | bash
```

Cette commande exécute un script venu d'Internet. Vérifie bien l'adresse avant de la lancer.

### 5. Le modèle d'IA et Telegram

```bash
openclaw onboard --install-daemon
```

L'assistant d'installation te demande ton modèle d'IA, puis ta messagerie. Pour Telegram, écris à **@BotFather**, crée ton bot et colle son jeton. Garde le mode **pairing** : un inconnu qui écrit au bot doit être approuvé par toi.

## ⚠️ Sécurité et coût

- **Le modèle d'IA tourne dans le cloud.** Ce que tu envoies à ton assistant part donc chez son fournisseur.
- **Fixe une limite de dépense** chez ce fournisseur avant de commencer.
- **Ne donne ni mots de passe, ni accès bancaire.** L'agent agit à ta place, et un texte piégé dans un mail ou une page web peut le tromper.
- **Active le bac à sable (sandbox)** : il n'est pas activé par défaut.
- Ne partage jamais le jeton de ton bot Telegram.

Documentation officielle : https://docs.openclaw.ai · Code : https://github.com/openclaw/openclaw

Informations vérifiées dans la documentation le 2 janvier 2027. Je n'ai pas testé l'installation sur un vrai Raspberry Pi pour ce guide. La voix et les animations de la vidéo sont créées avec l'IA.
