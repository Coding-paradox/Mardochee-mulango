# GRATUIT — 6 projets GitHub à découvrir (et les précautions à prendre)

**Mulango IA · Avancées technologiques**  
Guide gratuit en français, vérifié le 30 décembre 2026.

Le Reel présente six outils : SpotX, Stirling PDF, SmartTube, Win11Debloat, Immich et yt-dlp. Ils n'ont ni le même usage, ni les mêmes risques. Un dépôt public n'est pas une garantie de sécurité. Un logiciel gratuit ne rend pas gratuits les abonnements, services, fichiers protégés ou contenus auxquels il donne accès.

Ce guide indique les dépôts des **mainteneurs**, pas forcément ceux des éditeurs des services auxquels les outils se connectent. Les noms, prix, étoiles, versions et caractéristiques peuvent changer. Aucun logiciel n'a été installé sur ton ordinateur pour rédiger ce guide : les procédures et liens ont été vérifiés dans leurs documentations officielles.

## Les six liens promis

| N° | Projet | Usage | Mon conseil |
|---|---|---|---|
| 01 | [SpotX](https://github.com/SpotX-Official/SpotX) | Modification non officielle du client Spotify Windows | Lire et comprendre les risques ; garder Spotify officiel |
| 02 | [Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) | Fusion, édition et traitement de PDF | À essayer en premier, en mode local |
| 03 | [SmartTube](https://github.com/yuliskov/SmartTube) | Client vidéo tiers pour Android TV | Prudence accrue : incident de sécurité documenté |
| 04 | [Win11Debloat](https://github.com/Raphire/Win11Debloat) | Personnalisation et nettoyage de Windows | Tester les options une par une |
| 05 | [Immich](https://github.com/immich-app/immich) | Galerie et sauvegarde photo/vidéo auto-hébergées | Excellent si tu disposes d'un serveur et de vraies sauvegardes |
| 06 | [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Téléchargement de médias autorisés | Respecter les droits et les conditions des sources |

Recommandation : commence par Stirling PDF. Si tu souhaites économiser sur un stockage hébergé, étudie ensuite Immich. Ne lance pas les six installations à la fois.

---

## 1. SpotX — comprendre la modification de Spotify

**Dépôt du projet :** [SpotX-Official/SpotX](https://github.com/SpotX-Official/SpotX)  
**Plateforme :** version bureau Spotify pour Windows ; le dépôt précise que la version Microsoft Store ne convient pas à son programme de modification.

SpotX est un script communautaire qui modifie les fichiers de Spotify. Ses fonctions annoncées incluent des changements d'interface, la suppression de certains contenus publicitaires et, selon la configuration, le blocage des mises à jour. Il ne s'agit ni de Spotify officiel ni d'un abonnement Premium.

### À savoir avant toute installation

- Spotify interdit notamment la modification de son client et le contournement de ses publicités dans ses [règles d'utilisation](https://www.spotify.com/legal/user-guidelines/), sous réserve des exceptions prévues par la loi applicable. Un compte peut être suspendu en cas de violation.
- Une mise à jour du service peut casser un client modifié ; un programme qui empêche les mises à jour peut aussi priver l'utilisateur de correctifs de sécurité.
- Le projet demande de lancer des scripts PowerShell. Télécharger puis exécuter automatiquement un script provenant d'Internet est une opération sensible, même lorsque le projet a de nombreuses étoiles.
- La licence du code du projet ne donne aucun droit sur le logiciel Spotify ou les chansons disponibles dans son service.

**Ma recommandation :** utiliser la [version officielle de Spotify](https://www.spotify.com/download/) et les fonctionnalités prévues par la formule de ton choix. Le dépôt est fourni pour comprendre le projet présenté dans le Reel ; ce guide ne recommande pas de modifier Spotify pour contourner les publicités ou les conditions de son service.

### Comment revenir à la version officielle si SpotX est déjà présent

1. Ferme Spotify.
2. Dans Windows, ouvre **Paramètres > Applications > Applications installées** et désinstalle Spotify.
3. Réinstalle le client depuis le site officiel (ou Microsoft Store).
4. Vérifie que les mises à jour fonctionnent et que ton compte se connecte normalement.
5. Si un logiciel suspect a été installé, analyse l'ordinateur avec les outils de sécurité intégrés, vérifie les sessions de ton compte depuis Spotify et révoque celles que tu ne reconnais pas. Modifie ton mot de passe depuis un appareil fiable si tu suspectes une compromission.

Ne désactive pas Microsoft Defender, et ne télécharge pas une ancienne version de Spotify sur un miroir inconnu.

---

## 2. Stirling PDF — traiter ses documents localement

**Dépôt :** [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)  
**Téléchargement officiel :** [stirling.com/download](https://www.stirling.com/download)  
**Documentation :** [Installer le logiciel de bureau](https://docs.stirlingpdf.com/Desktop/Install/)

Stirling permet d'effectuer des opérations courantes sur des PDF : assembler des documents, extraire ou réorganiser des pages, convertir, compresser, reconnaître du texte (OCR), éditer, annoter ou signer. Certaines opérations dépendent de la version et du mode choisi. Le projet a une base ouverte et des fonctionnalités commerciales ; il ne faut pas supposer que tout est illimité et gratuit. L'éditeur confirme l'utilisation manuelle de l'éditeur PDF dans ses [conditions](https://www.stirling.com/legal/eula) ; les fonctions d'automatisation et d'IA peuvent avoir des quotas ou être payantes ([offres actuelles](https://www.stirling.com/pricing)).

### Installation sous Windows sans Docker

1. Consulte la [page de téléchargement](https://www.stirling.com/download).
2. Dans Windows, ouvre **Paramètres > Système > Informations système** et repère « Type du système ». Sélectionne x64 pour la plupart des PC Intel/AMD ou ARM64 si ton processeur est ARM.
3. Télécharge l'installateur de bureau officiel adapté.
4. Lance l'installation et lis les avertissements. Si ton entreprise fournit un poste administré, demande son autorisation au préalable.
5. Dans l'application, sélectionne **Continue without signing in** (continuer sans compte) pour utiliser le mode **Local Only** s'il est disponible.
6. Vérifie dans les paramètres le mode de connexion. Un document que l'outil ne peut pas traiter localement ne doit pas être envoyé automatiquement à un service externe.

Si la fenêtre ne s'affiche pas, consulte le guide officiel : WebView2 peut être nécessaire. Télécharge-le uniquement auprès de Microsoft.

### Exercice 1 : fusionner deux PDF

- Crée deux documents de test, par exemple une page « Devis fictif » et une page « Annexe fictive », puis exporte-les en PDF.
- Dans Stirling, sélectionne l'outil de fusion.
- Ajoute les deux fichiers, place-les dans le bon ordre et produis un nouveau PDF.
- Ouvre le PDF obtenu : il doit comporter les deux pages dans l'ordre souhaité.

### Exercice 2 : compresser ou extraire des pages

- Travaille sur une copie d'un document fictif.
- Utilise l'outil de compression et compare la taille avant/après ; vérifie que le texte reste lisible.
- Utilise l'outil de séparation/extraction pour récupérer une page précise.
- Enregistre chaque résultat sous un nouveau nom.

### Signature, OCR et confidentialité

Une signature dessinée ou une image de signature ne fournit pas la même preuve qu'une signature numérique avec certificat. Ne signe que tes propres documents ou ceux pour lesquels tu disposes de l'autorisation nécessaire. Ne modifie pas un justificatif officiel pour en falsifier le contenu. Une signature numérique existante peut devenir invalide après modification.

Pour les documents privés, teste d'abord sur des données fictives. Le service cloud et le mode local n'ont pas le même fonctionnement : certaines opérations cloud transmettent les fichiers à un serveur. Consulte la [FAQ confidentialité et traitement](https://docs.stirlingpdf.com/Tools/FAQ/). Pour des documents nécessitant un caviardage, utilise un vrai outil de suppression des données, puis vérifie que le texte caché n'est plus sélectionnable ni récupérable.

---

## 3. SmartTube — un client tiers pour Android TV

**Dépôt du mainteneur :** [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube)  
**Site indiqué par le dépôt :** [smarttubeapp.github.io](https://smarttubeapp.github.io/)  
**Versions du mainteneur :** [Releases GitHub](https://github.com/yuliskov/SmartTube/releases)

SmartTube est destiné aux téléviseurs et boîtiers sous Android TV ou Google TV, avec une interface pour télécommande, des réglages de lecture et une intégration SponsorBlock. Il n'est pas une application officielle YouTube. Les règles du service et les droits des créateurs restent applicables.

### Attention : un incident de sécurité est signalé par le développeur

Le README du dépôt comporte une annonce indiquant qu'un environnement de développement a été infecté, que certaines versions ont pu être affectées et que les clés publiques ont pu être compromises. Le mainteneur indique avoir rétabli un environnement propre et instauré des analyses des nouvelles versions. Ce sont les déclarations du projet, pas une preuve indépendante de sécurité.

**Lis d'abord l'[annonce du dépôt](https://github.com/yuliskov/SmartTube#important-announcement-about-the-app).** Je recommande de privilégier l'application YouTube officielle, particulièrement si tu utilises ton compte Google principal. Ne télécharge jamais d'APK depuis des blogs, des sites de mod APK ou des chaînes de messagerie inconnues.

### Vérifier la compatibilité et le mode d'installation

| Appareil | Compatibilité annoncée |
|---|---|
| Android TV, Google TV, boîtier TV Android | Compatible selon la version et l'appareil |
| Certains anciens Fire TV sous Android | À vérifier selon la génération |
| Fire TV sous Vega OS (p. ex. Fire Stick 4K Select) | Non compatible |
| Samsung Tizen, LG webOS, Apple TV | Pas de version native prise en charge |
| Téléphone ou tablette Android | Pas d'assistance officielle du projet |

Le dépôt décrit une installation par APK sur les appareils compatibles. Si tu évalues un client tiers sur un appareil personnel de test, consulte la section [Installation du mainteneur](https://github.com/yuliskov/SmartTube#installation), vérifie l'origine et la version de l'APK, lis l'annonce de sécurité et garde les protections système activées. Si l'appareil ou les protections refusent le fichier, ne les désactive pas pour forcer l'installation. Ne partage jamais ton mot de passe ou un code de connexion avec un site tiers. Les paramètres de contournement des publicités ne font pas partie du tutoriel.

### Si SmartTube a déjà été installé

- Vérifie la version et les annonces publiées par le projet.
- En cas de doute, désinstalle l'application et utilise la version officielle provenant de la boutique de ton appareil.
- Depuis ton compte Google, [vérifie les connexions aux applications tierces](https://myaccount.google.com/security) et supprime les accès que tu ne reconnais pas ou n'utilises plus.
- Vérifie que les protections de la TV sont actives.

**Alternative officielle :** [YouTube](https://www.youtube.com/) et les fonctionnalités autorisées selon ton offre et ton appareil. Respecte les [conditions de YouTube](https://www.youtube.com/t/terms).

---

## 4. Win11Debloat — alléger Windows sans casser son PC

**Dépôt :** [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat)  
**Versions :** [Releases officielles](https://github.com/Raphire/Win11Debloat/releases/latest)  
**Documentation :** [How To Use](https://github.com/Raphire/Win11Debloat/wiki/How-To-Use)

Ce script PowerShell permet de sélectionner des applications préinstallées à retirer et de modifier certaines options d'interface ou de confidentialité de Windows 10/11. Ce n'est pas un nouvel antivirus, un réparateur de pilotes ou un moyen d'augmenter physiquement la RAM. Les gains varient.

### Avant toute modification

1. Sauvegarde tes documents et tes projets sur un autre support.
2. Utilise la recherche Windows « Créer un point de restauration ». Vérifie que la protection du disque système est activée, puis crée un point intitulé « Avant Win11Debloat ». Assure-toi que le point a effectivement été créé.
3. Note la version Windows avec `winver`, les réglages importants et les logiciels nécessaires.
4. Ne lance pas ce script sur un PC de travail ou d'école administré sans autorisation.

### Méthode manuelle et progressive

1. Télécharge `Win11Debloat.zip` dans les releases officielles plutôt que d'exécuter directement une commande téléchargée depuis Internet.
2. Fais analyser l'archive avec ton antivirus et extrais-la dans un dossier distinct.
3. Consulte les fichiers et la documentation du projet ; si tu ne peux pas vérifier leur origine et comprendre les changements, reste avec les paramètres Windows intégrés.
4. Sur un PC de test avec sauvegarde, ouvre le fichier `Run.bat` du dossier extrait. Le projet indique que des droits administrateur sont nécessaires. N'accepte cette élévation que pour l'archive officielle que tu as vérifiée.
5. Choisis le mode **Custom** (personnalisé). Ne sélectionne pas toutes les options simultanément.
6. Sélectionne d'abord des changements cosmétiques simples, par exemple les suggestions de Windows ou une application effectivement inutile dont tu connais la fonction.
7. Vérifie le récapitulatif avant d'appliquer. Conserve le fichier de sauvegarde du registre généré par l'outil.
8. Après redémarrage, teste le démarrage, le réseau, le son, Windows Update et tes logiciels de travail.

**Évite de désactiver** Microsoft Defender, le pare-feu, Windows Update, les pilotes audio/réseau, les services système dont tu ignores la fonction, Microsoft Store si tu en as besoin et les composants nécessaires à WSL, Docker ou tes projets de développement. Ne contourne pas un avertissement antivirus.

### Mesurer le résultat

Ouvre le Gestionnaire des tâches après un redémarrage normal. Note le nombre d'applications au démarrage, l'activité CPU et la RAM utilisée après deux minutes sans lancer de programme. Compare les mesures avant et après, dans les mêmes conditions. Ne te fie pas seulement à l'impression de vitesse.

### Annuler les changements

Le [guide de restauration officiel](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes) explique les mécanismes de retour arrière. Selon la modification, il est possible de relancer le script pour décocher une option, de réinstaller des applications depuis Microsoft Store ou de restaurer les réglages sauvegardés. Une restauration système peut retirer des applications, pilotes et mises à jour installés après le point : elle ne remplace pas une sauvegarde de fichiers.

---

## 5. Immich — héberger sa propre galerie photo et vidéo

**Dépôt :** [immich-app/immich](https://github.com/immich-app/immich)  
**Site :** [immich.app](https://immich.app/)  
**Installation officielle :** [Docker Compose](https://docs.immich.app/install/docker-compose/)  
**Applications :** liens Android et iOS dans le [démarrage rapide](https://docs.immich.app/overview/quick-start/).

Immich est un gestionnaire auto-hébergé de photos et de vidéos : tu contrôles le serveur où les fichiers sont stockés. Il fournit une galerie, des albums et des fonctions de recherche ; l'application mobile peut transférer des médias vers ce serveur.

### Ce qu'il faut prévoir

D'après les [prérequis actuels du projet](https://docs.immich.app/install/requirements/), le serveur nécessite au minimum 6 Go de RAM et 2 cœurs CPU, avec 8 Go et 4 cœurs recommandés. L'espace requis comprend les originaux, miniatures, transcodages, la base de données et les sauvegardes. Prévois une marge plutôt que de remplir le disque.

- Un PC, mini-PC, NAS compatible ou serveur Linux 64 bits ; Linux est le choix recommandé.
- Docker Engine avec le plugin Compose. Windows et macOS via Docker Desktop/WSL2 sont possibles mais moins recommandés par le projet.
- Un disque local fiable pour PostgreSQL, un disque pour les médias et un autre support de sauvegarde.
- Une connexion Internet pour les images Docker et les mises à jour, même si les usages locaux peuvent ensuite fonctionner sur un réseau privé.
- Un serveur alimenté et accessible lors des synchronisations. L'électricité, le matériel, le stockage et un éventuel hébergement ne sont pas gratuits.

### Installation locale de démonstration (Linux, accès limité au PC)

Les commandes suivantes supposent une installation Linux personnelle disposant déjà de Docker Engine et Docker Compose provenant de [docs.docker.com](https://docs.docker.com/engine/install/). Ce n'est pas une procédure de migration d'un serveur existant.

Crée un dossier **neuf** :

```bash
mkdir -p ~/immich-demo
cd ~/immich-demo
docker compose version
```

Depuis la même version stable indiquée sur les [releases du projet](https://github.com/immich-app/immich/releases), télécharge les deux fichiers officiels `docker-compose.yml` et `example.env`. Place-les dans ce dossier et renomme `example.env` en `.env`. Conserve les fichiers d'une même version ; ne mélange pas ceux de plusieurs versions.

Ouvre `.env` dans un éditeur. Pour un nouveau serveur de test, les paramètres essentiels ressemblent à :

```dotenv
UPLOAD_LOCATION=./library
DB_DATA_LOCATION=./postgres
TZ=Africa/Lubumbashi
# IMMICH_VERSION : garder la valeur compatible de la release téléchargée
# DB_PASSWORD : remplacer par un secret aléatoire unique (lettres/chiffres)
```

Garde les autres valeurs du fichier fourni. Renseigne réellement `DB_PASSWORD` avec un mot de passe aléatoire avant le démarrage, sans le publier ni l'inscrire dans un dépôt Git. N'utilise pas le mot de passe par défaut. Le service PostgreSQL doit rester interne.

**Pour le premier essai sur la même machine**, trouve le mappage de port du service `immich-server` (souvent `2283:2283` dans les versions actuelles) et limite-le à l'adresse locale, si ces valeurs correspondent à ton fichier :

```yaml
ports:
  - "127.0.0.1:2283:2283"
```

Ne crée pas un deuxième mappage. Vérifie la syntaxe YAML et n'applique pas ces changements à une installation existante sans en comprendre les conséquences.

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Après démarrage, ouvre [http://127.0.0.1:2283](http://127.0.0.1:2283) dans le navigateur du serveur. Crée un compte administrateur avec un mot de passe unique ; utilise un compte ordinaire distinct pour ton usage quotidien.

### Cas Windows

Ne place pas la base PostgreSQL dans un dossier NTFS/exFAT monté depuis Windows ou dans un partage réseau. La documentation officielle précise les contraintes de permissions et propose un volume Docker nommé `pgdata` pour la base si nécessaire : consulte [les exigences Windows](https://docs.immich.app/install/requirements/#special-requirements-for-windows-users). N'efface aucune base existante. Pour un premier projet, un serveur Linux dédié est plus simple à maintenir.

### Tester photos et vidéos sans prendre de risques

1. Crée trois images de test non sensibles.
2. Importe-les dans Immich. Vérifie leur résolution, la date, l'album et que tu peux télécharger une copie complète.
3. Pour connecter un téléphone, ton serveur devra être joignable sur ton réseau privé. Configure uniquement un accès restreint au réseau domestique de confiance, et non une redirection de port vers Internet ; le lien loopback ci-dessus ne fonctionne pas depuis un autre appareil. Consulte [Post installation](https://docs.immich.app/install/post-install/). Pour un accès distant, utilise une solution correctement authentifiée et chiffrée, avec l'aide d'un administrateur compétent.
4. Installe l'application mobile officielle depuis les liens du projet, renseigne l'adresse réelle de ton serveur privé, connecte-toi et sélectionne un seul album de test.
5. Vérifie chaque fichier sur le serveur, puis fais une sauvegarde indépendante.
6. **Ne supprime pas les photos originales de ton téléphone** pour libérer de l'espace tant que tu n'as pas vérifié toutes les copies et une restauration.

### Sauvegarder Immich correctement

Immich n'est pas, à lui seul, une sauvegarde suffisante. Il faut conserver les fichiers médias **et** les données de PostgreSQL, selon les instructions correspondant à ta version. Une copie du dossier des photos sans les métadonnées peut empêcher de restaurer la galerie à l'identique.

- Garde idéalement trois copies, sur deux types de supports, dont une dans un lieu distinct (règle 3-2-1).
- Utilise la sauvegarde de base prise en charge et copie les fichiers de `UPLOAD_LOCATION` sur un support séparé.
- Protège les sauvegardes, notamment si les photos sont personnelles.
- Fais un essai de restauration dans une instance séparée, en suivant le [guide Backup and restore](https://docs.immich.app/administration/backup-and-restore/).
- Avant une mise à jour, lis les notes de version, sauvegarde et conserve les versions exactes. N'utilise jamais `docker compose down -v` sur ton instance de production pour résoudre un simple problème : cela peut supprimer les volumes.

---

## 6. yt-dlp — sauvegarder uniquement des vidéos dont le téléchargement est autorisé

**Dépôt :** [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)  
**Versions officielles :** [Releases](https://github.com/yt-dlp/yt-dlp/releases/latest)  
**Documentation des commandes :** [README](https://github.com/yt-dlp/yt-dlp#usage-and-options)

yt-dlp est un programme en ligne de commande qui reconnaît différents sites et certains formats de médias. Il ne s'agit pas d'un service de streaming gratuit et il ne confère aucun droit de télécharger de la musique, des films ou d'autres œuvres protégées.

**Précision historique :** le projet temporairement retiré puis rétabli par GitHub en novembre 2020 était **youtube-dl**, le projet dont yt-dlp est dérivé. Ce n'était pas yt-dlp lui-même. Voir [l'annonce de GitHub](https://github.blog/news-insights/policy-news-and-insights/standing-up-for-developers-youtube-dl-is-back/).

### Installation sous Windows 10/11

1. Vérifie l'architecture de Windows dans **Paramètres > Système > Informations système**.
2. Ouvre la page des releases. Télécharge `yt-dlp.exe` pour Windows x64, ou le binaire ARM64 correspondant si tu utilises Windows sur ARM.
3. Vérifie les sommes SHA-256 publiées pour la version téléchargée ; évite les installateurs republiés sur des sites de téléchargement tiers.
4. Place le programme dans un dossier dédié, par exemple `C:\Outils\yt-dlp`.
5. Ouvre PowerShell dans ce dossier, puis exécute :

```powershell
Set-Location "C:\Outils\yt-dlp"
Get-FileHash .\yt-dlp.exe -Algorithm SHA256
.\yt-dlp.exe --version
.\yt-dlp.exe --help
```

Si tu as une autre architecture, utilise le nom exact de l'exécutable correspondant. Pour les mises à jour, utilise les versions officielles et consulte leurs notes de sécurité. FFmpeg est nécessaire pour certaines opérations, mais n'est pas requis pour vérifier la version du programme.

### Exercice : sauvegarder une vidéo personnelle de test

Crée une courte vidéo **originale sans musique protégée** et publie-la sur un espace de test dont tu contrôles le téléchargement (par exemple un fichier MP4 public sur ton propre site temporaire, si tu as le droit de le publier). Ne publie pas de fichier confidentiel. Utilise uniquement une adresse qui permet explicitement le téléchargement direct.

```powershell
# Remplace l'adresse d'exemple par celle de TA propre vidéo autorisée.
$url = "https://example.com/ma-video-de-test.mp4"
.\yt-dlp.exe --no-playlist -o "%(title)s.%(ext)s" $url
```

`example.com` est un exemple : il n'héberge pas ta vidéo. Si le fichier est directement téléchargeable depuis ton propre serveur, l'option de téléchargement intégrée au navigateur suffit également. Ouvre la copie et compare sa durée avec l'original.

Pour tes vidéos déjà publiées sur YouTube, privilégie la [fonction officielle YouTube Studio ou Google Takeout](https://support.google.com/youtube/answer/56100/). Ne récupère pas de chansons commerciales, de films, de clips protégés ou de médias privés d'autrui. Ne contourne pas une restriction d'accès, un abonnement, un DRM ou une interdiction de téléchargement. Respecte la licence et les [conditions de la plateforme](https://www.youtube.com/t/terms).

---

## Checklist de sécurité commune

- [ ] Je suis sur le vrai dépôt du mainteneur, pas une copie au nom ressemblant.
- [ ] J'ai lu le README, les releases et les avis de sécurité.
- [ ] J'ai vérifié les empreintes/signatures si elles sont publiées.
- [ ] Je n'exécute pas de code téléchargé aveuglément et je ne désactive pas Defender ou Play Protect.
- [ ] Je n'utilise pas mon compte principal dans un client tiers non vérifié.
- [ ] J'ai sauvegardé mes fichiers avant un changement système.
- [ ] Je respecte les droits d'auteur, licences et conditions des services.
- [ ] J'ai testé avec des fichiers fictifs et je sais revenir en arrière.

## Pour aller plus loin

Les étoiles GitHub signalent l'intérêt d'une communauté, pas la fiabilité, l'absence de logiciel malveillant ou la légalité de tous les usages. Un même projet peut être libre côté code et dépendre d'un service qui applique d'autres règles.

**Avancées technologiques · Mulango IA**

Quel outil t'intéresse le plus ? Dis-le en commentaire. Abonne-toi pour recevoir d'autres guides pratiques.
