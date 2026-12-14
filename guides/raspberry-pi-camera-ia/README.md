# CAMÉRA : ton premier projet de vision avec un Raspberry Pi

**Mulango IA · Avancées technologiques** | Guide du Reel **CAMÉRA**

Le Raspberry Pi reçoit les images, ton programme décide quoi en faire et Claude Code t’aide à écrire et à tester ce programme. Pour commencer, on va repérer si une voiture miniature occupe une place de parking. Aucun besoin de filmer des personnes.

## 1. Quoi acheter

| Matériel | Comment choisir |
| --- | --- |
| Raspberry Pi | Si tu as déjà un Pi 4, commence avec lui. Pour un nouveau projet de vision, un Pi 5 donne davantage de marge. Un Zero 2 W peut servir pour une démo légère, sans présumer qu'il tiendra un débit vidéo élevé. |
| Caméra compatible | Un [Camera Module 3](https://www.raspberrypi.com/documentation/accessories/camera.html) est un choix documenté pour ce tutoriel. Pour un autre modèle, vérifie sa compatibilité avec Raspberry Pi OS et les outils `rpicam` avant d'acheter. |
| Nappe adaptée | Pi 4 : port caméra standard. Pi 5 et Pi Zero : port mini côté Pi. Vérifie les deux extrémités et le contenu de la boîte. |
| Le reste | Une microSD pour Raspberry Pi OS, une alimentation adaptée à ta carte, un support stable pour la caméra et de quoi accéder au terminal. |

Le prix de la caméra seule ne donne pas le coût du montage. Compte aussi la nappe, l'alimentation et la carte si tu ne les as pas déjà.

## 2. Brancher et tester la caméra

1. Installe [Raspberry Pi OS avec Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Éteins et débranche le Pi. Branche la nappe en suivant le [schéma officiel de ton modèle de Pi](https://www.raspberrypi.com/quickstart/raspberry-pi-camera-module-3-quick-start-guide/). N'insère ou ne retire pas la nappe sous tension.
3. Redémarre et lance ces deux commandes **sur le Pi**, dans le terminal :

```bash
rpicam-hello --list-cameras
rpicam-still --nopreview -t 2000 -o test.jpg
```

Le premier test doit lister le capteur. Le second doit créer `test.jpg` : vise une feuille ou un objet et ouvre l'image pour vérifier le cadrage. Si le capteur n'apparaît pas, rééteins le Pi et vérifie le sens de la nappe, ses deux connexions et le port. Si la commande manque, vérifie d'abord le système installé et la [documentation des commandes caméra](https://www.raspberrypi.com/documentation/accessories/camera-software.html). Termine ce test avant de demander du code à Claude.

## 3. Installer Claude Code et préparer le projet

Sur ton PC, ouvre un dossier vide dans VS Code. Dans **Extensions**, installe **Claude Code** publié par Anthropic, puis ouvre son panneau et connecte-toi selon la [documentation officielle](https://code.claude.com/docs/en/vs-code). Vérifie que ton compte a accès à Claude Code et les conditions de facturation avant d'utiliser une API. Claude Code peut rester sur le PC : tu testes d'abord le programme sur des images d'exemple, puis tu copies le projet sur le Pi pour le test avec la caméra. Ne donne pas à Claude d'images de clients ni de mots de passe.

## 4. Trois prompts prêts à copier

### A. Place de parking libre ou occupée (le premier test à faire)

Dessine une place sur une feuille. Fixe la caméra au-dessus et prends deux photos, une vide et la seconde avec la voiture. Garde le même cadrage.

```text
Crée en Python un prototype de détection de place occupée pour une maquette.
Commence par un mode images : je fournis une image vide de référence, une image
à tester et les coordonnées de la zone. Compare seulement la zone cadrée.
Rends LIBRE, OCCUPÉE ou INCERTAIN si la lumière ou le cadrage empêche une décision.
Ajoute les commandes d’installation et de lancement dans un README, puis un mode
caméra locale sur Raspberry Pi avec Picamera2. N'envoie et ne conserve aucune image
dans ce mode. Ajoute des tests pour vide, occupée et image manquante.
Ne prétends pas avoir testé sur le Pi.
```

**Valide** : vide → libre ; voiture → occupée ; caméra débranchée → erreur explicite, jamais « libre » par défaut. Refais le test avec une ombre ou une variation de lumière.

### B. Compter les entrées dans un café (démo sur maquette)

```text
Propose un compteur local d'objets pour une ligne tracée sur une maquette.
Commence avec une suite d'images de test ou des positions synthétiques. Compte
séparément entrée et sortie. Un objet immobile sur la ligne ne doit pas être
compté deux fois. Affiche uniquement les totaux, sans conserver les images.
Donne des tests pour une entrée, une sortie, un demi-tour et deux passages.
N'utilise ni reconnaissance faciale ni service cloud.
```

**Valide** : fais 10 passages de pions, vérifie les totaux à la main et teste un demi-tour. Ne déploie pas une caméra sur des personnes sans vérifier la réglementation applicable et les conditions d'information et de consentement.

### C. Simuler une alerte de chute (sans filmer personne)

```text
Écris un simulateur local Python pour une maquette de détection de chute.
Prends des états synthétiques en entrée : debout, allongé, inconnu ou signal perdu.
Si la figurine reste allongée au-delà d'un délai configurable, affiche « Alerte test »
sur l'écran local, une seule fois. Si le signal est perdu, affiche « Données manquantes ».
Ne contacte personne. Donne des tests pour une alerte, un retour à la normale et
une mise hors service de la caméra.
```

**Valide** : l'alerte test se déclenche une seule fois ; un signal perdu ne ressemble pas à un état normal. C'est une démo, pas un système de sécurité ou de secours. Ne demande à personne de simuler une chute et ne remplace pas un dispositif d'alerte fiable par ce prototype.

---

Commence par la place de parking. Quand les cas simples passent, teste les ombres, les objets qui ne devraient rien déclencher et la perte de la caméra. Un résultat « incertain » vaut mieux qu'un faux « libre ».
