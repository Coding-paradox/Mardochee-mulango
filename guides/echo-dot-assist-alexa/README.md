# ALEXA — Transformer un ancien Echo en assistant vocal avec Claude

**Mulango IA · Avancées technologiques** | 29 décembre 2026

Ce guide accompagne le Reel ALEXA. Il explique comment réutiliser une enceinte Amazon Echo compatible avec **Home Assistant** et choisir Claude, OpenAI ou une IA locale comme moteur de conversation.

> ⚠️ **À lire avant de commencer.** Le projet communautaire echo-dot-assist n'est pas une mise à jour officielle d'Amazon. Il modifie le système de l'enceinte ; la procédure peut effacer ses données, compromettre la sécurité de l'appareil ou le rendre inutilisable. Le mainteneur précise que le code n'a pas fait l'objet d'un audit indépendant. Travaille uniquement sur ton propre appareil de test, que tu acceptes de perdre. Nous n'avons pas effectué de flash matériel pour ce guide. Ne tente aucune manipulation sur un appareil indispensable et ne force jamais un modèle ou un firmware incompatible.

## 1. Comprendre le principe

Le projet présenté est [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist), sous licence MIT pour son propre code. Il conserve le traitement audio et la détection du mot de réveil par l'Echo, et remplace la partie Alexa par le programme hassmic. L'enceinte devient un satellite vocal de Home Assistant.

```text
Ta voix
   ↓
Echo compatible + echo-dot-assist (microphone et mot de réveil)
   ↓  réseau local
Home Assistant Assist
   ├── Reconnaissance vocale (par exemple Whisper)
   ├── Agent de conversation (Home Assistant, Claude, OpenAI ou Ollama)
   ├── Contrôle des appareils autorisés
   └── Synthèse de parole (par exemple Piper)
   ↓
Haut-parleur Echo
```

Claude ne s'installe pas directement dans l'enceinte. Home Assistant traite la demande et utilise le moteur configuré. Le mot de réveil peut rester « Alexa » même si la réponse est produite ailleurs. Une intégration Cloud utilise Internet ; pour garder le traitement entièrement local, il faut également choisir reconnaissance vocale, agent et synthèse vocale locaux.

## 2. Vérifier ton modèle exact

Retourne l'appareil et lis la référence sur son étiquette. Ne te fie pas à sa forme, son année d'achat ou au seul nom commercial. Plusieurs versions d'un même Echo se ressemblent.

État indiqué par le projet au 29 décembre 2026 :

| Appareil | Référence | Nom interne | État / difficulté |
| --- | --- | --- | --- |
| Echo Dot 2 (2016) | RS03QR | biscuit | Testé par le projet ; câble micro-USB de données, sans soudure |
| Echo Dot 3 (2018) | D9N29T | donut | Testé ; ouverture et accès aux points de test ; Fire OS 6574.1 |
| Echo 2 (2017) | XC56PY | radar | Testé ; ouverture et soudure nécessaires |
| Echo Show 5 (2019) | H23K37 | checkers | Testé ; micro-USB |
| Echo Show 5 (2021) | C76N8S | cronos | Testé ; micro-USB |
| Echo Show 8 (2019) | C7H6N3 | crown | Testé ; micro-USB |
| Echo Show 8 (2021) | A8H3N2 | athena | Testé ; procédure spécifique de déblocage |
| Echo Input (2018) | C1125P | cupcake | Testé ; micro-USB, sortie audio externe nécessaire |
| Echo Dot 4 (2020) | B7W64E | brownie | Pris en charge plus récemment ; ouverture et soudure |
| Echo Dot 5 (2022) | C2N6L4 | cannoli | Expérimental ; procédure guidée pas encore validée sur un Dot selon le projet |
| Echo 4 (2020) | L4S3RE | laser | Port expérimental, installation manuelle |

**À éviter pour ce tutoriel :** Echo Dot 3 révision C78MP8, version horloge 36EBT3, Echo Pop et modèles dont la prise en charge n'est pas confirmée. Les versions avec horloge ne sont pas forcément équivalentes. La compatibilité évolue : consulte toujours [la liste officielle des modèles](https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/MODELS.md) et [la page du modèle](https://github.com/Gamer92000/echo-dot-assist#supported-echos).

Le fait qu'un appareil figure dans la liste ne signifie pas que **sa version actuelle du firmware** peut être déverrouillée. Certains appareils déjà mis à jour ne sont pas modifiables avec les méthodes documentées. Ne tente pas une rétrogradation à l'aveugle.

**Mon conseil pour débuter :** le Dot 2 RS03QR de 2016 est le modèle présenté dans la vidéo, car le projet documente une connexion sans démontage ni soudure. Même sur ce modèle, le risque de panne définitive existe.

## 3. Matériel et logiciels nécessaires

- Une enceinte Echo compatible, de préférence une ancienne unité de test.
- Son alimentation adaptée et un câble USB qui transporte des données (pas seulement la charge).
- Un PC sous Linux installé ou démarré sur une clé USB Live. Pour le déverrouillage, le projet exige un accès USB direct ; WSL et les machines virtuelles ne sont pas la voie documentée. Windows 10/11 avec Git Bash peut servir pour la suite, **après le déverrouillage**.
- Git, Python 3, outils Android ADB/Fastboot, utilitaires Linux nécessaires au programme d'installation. Il indique les dépendances manquantes.
- Un ordinateur ou mini-PC qui héberge Home Assistant, disponible lorsque tu veux utiliser ton Echo. Un Home Assistant récent (au minimum **2026.8** d'après le projet), avec Assist fonctionnel.
- Un réseau Wi-Fi privé avec mot de passe WPA2, accessible par Home Assistant. Pas de portail captif ni de réseau d'entreprise pour l'installation de référence.
- Une connexion Internet pour les téléchargements initiaux, et pour Claude ou OpenAI si tu choisis un service cloud. Pour Ollama, la mémoire et les capacités du PC doivent correspondre au modèle choisi.

**Attention au courant :** évite de commencer si une coupure électrique est probable. Une interruption pendant la réécriture du système peut être fatale à l'enceinte. Utilise une alimentation stable. Ne démonte pas et ne soude pas si tu n'as pas les compétences nécessaires.

## 4. Installer Home Assistant et tester Assist AVANT de modifier l'Echo

Commence ici, même si tu ne possèdes pas encore d'Echo. Tu peux tester le résultat sur ton téléphone et décider ensuite si la conversion de l'enceinte vaut le risque.

### Installer le serveur

Consulte le [guide d'installation Home Assistant](https://www.home-assistant.io/installation/). Choisis Home Assistant OS sur un matériel compatible (mini-PC, Raspberry Pi ou appareil dédié), ou une méthode adaptée à ton infrastructure. Home Assistant OS simplifie l'installation des applications vocales locales.

1. Installe et démarre Home Assistant selon la méthode retenue ; ne réinstalle pas un serveur déjà opérationnel.
2. Termine la configuration, crée un compte utilisateur et protège son accès.
3. Vérifie que ton téléphone et le serveur communiquent sur le réseau local.
4. Dans l'interface, ajoute une lampe connectée compatible **déjà en ta possession** et vérifie qu'elle répond aux commandes manuelles. Ne manipule pas les câbles secteur.

### Créer un assistant vocal en français

Le [tutoriel Assist local](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/) détaille la configuration.

1. Sur Home Assistant OS, installe et démarre les applications Whisper (reconnaissance ouverte) et Piper (synthèse vocale). Pour des commandes domotiques simples, Speech-to-Phrase peut être plus léger, mais il est limité pour des conversations libres.
2. Dans **Paramètres → Appareils et services**, ajoute les services Wyoming détectés, si nécessaire.
3. Dans **Paramètres → Assistants vocaux → Ajouter un assistant**, choisis un nom, la langue française, l'agent de conversation Home Assistant, Whisper en français et une voix Piper française.
4. Dans les réglages de l'assistant, expose seulement ta lampe de test, pas tous les appareils de la maison.
5. Ouvre Assist depuis le tableau de bord ou l'application mobile Home Assistant. Écris puis prononce « Allume la lampe de test ». Vérifie l'état affiché et constate l'allumage. Fais l'opération inverse.

Si cette étape échoue, **ne modifie pas encore l'Echo**. Corrige le réseau, la reconnaissance vocale ou l'intégration de la lampe. Un satellite ne peut pas réparer un serveur Assist qui ne fonctionne pas.

## 5. Choisir qui répond

| Solution | Fonctionne où ? | Coût |
| --- | --- | --- |
| Agent Home Assistant | Sur ton serveur | Pas d'API de modèle à payer ; matériel et électricité |
| Claude (Anthropic) | Cloud | API payante à l'usage |
| OpenAI | Cloud | API payante à l'usage |
| Ollama + modèle local | Sur un ordinateur de ton réseau | Pas de frais par requête pour un modèle local ; ressources matérielles nécessaires |

Une souscription à Claude ou ChatGPT dans une application ne garantit pas des crédits API utilisables par Home Assistant. Vérifie séparément ton accès, tes éventuels crédits et ta facturation API. Les tarifs dépendent des modèles et du volume. Ne confonds pas « projet open source » et « service IA entièrement gratuit ».

### Option A — Claude

1. Vérifie les conditions d'accès au service et ses [tarifs officiels](https://platform.claude.com/docs/en/about-claude/pricing).
2. Crée une clé API dans la [console Anthropic](https://console.anthropic.com/) si tu choisis cette option, active la facturation et surveille l'utilisation. Ne publie jamais cette clé.
3. Dans Home Assistant : **Paramètres → Appareils et services → Ajouter une intégration → Anthropic**.
4. Saisis ta clé dans l'interface de configuration, pas dans un prompt ni dans GitHub.
5. Crée un nouvel assistant vocal, par exemple « Claude Maison », avec la même langue, reconnaissance et voix que précédemment. Sélectionne l'agent de conversation Anthropic.
6. Commence en mode questions-réponses, sans outils de commande. Teste une question générale. Si tu veux contrôler une lampe, active seulement le jeu d'outils de contrôle des appareils (Device control) et expose uniquement la lampe. Évite le jeu d'outils administrateur. Désactive la recherche web et les outils additionnels inutiles pour ce test.
7. Si Home Assistant propose de privilégier les commandes locales, laisse cette option pour les actions simples. Une lampe allumée ne prouve pas que Claude a traité la demande : l'agent local peut l'avoir fait avant lui.

Documentation : [Intégration Anthropic](https://www.home-assistant.io/integrations/anthropic/).

### Option B — OpenAI

Le principe est le même : crée une clé authentique depuis [OpenAI Platform](https://platform.openai.com/api-keys) avec une facturation contrôlée. Ajoute **OpenAI** dans Home Assistant, choisis un agent de conversation et configure un assistant vocal séparé. Contrôle uniquement les entités explicitement autorisées.

Documentation : [Intégration OpenAI](https://www.home-assistant.io/integrations/openai_conversation/) · [Tarifs API](https://developers.openai.com/api/docs/pricing).

### Option C — Ollama (IA locale)

1. Installe [Ollama](https://ollama.com/download) sur un PC adapté, puis choisis un modèle local compatible avec ses ressources. Évite les modèles portant un suffixe cloud si ton objectif est de rester hors ligne.
2. Teste d'abord le modèle sur ce PC. Si tu souhaites qu'il pilote les appareils, choisis un modèle prenant en charge les appels d'outils (*tool calling*), et vérifie cette fonctionnalité.
3. Configure le serveur Ollama pour qu'il soit joignable **uniquement depuis ton réseau privé**, idéalement par Home Assistant comme seul client autorisé. Ne redirige pas son port vers Internet.
4. Dans Home Assistant, ajoute l'intégration Ollama. Renseigne son adresse interne (par exemple `http://192.168.1.50:11434` ; remplace l'IP par celle de ton PC) puis le modèle local.
5. Crée un assistant vocal « IA locale » et sélectionne Ollama comme agent de conversation. Vérifie que Whisper/Piper sont également locaux. Commence sans outils de commande.

Documentation : [Intégration Ollama](https://www.home-assistant.io/integrations/ollama/). Un modèle local peut répondre lentement sans assez de RAM ou de puissance de calcul. Le serveur doit rester allumé.

## 6. Transformer l'Echo Dot 2 RS03QR (partie avancée)

**Arrête-toi ici si tu n'acceptes pas le risque de perdre ton appareil.** Tu peux utiliser Assist sur smartphone, ou un satellite officiel Home Assistant, sans modifier un Echo.

### Préparer

- Vérifie deux fois la référence RS03QR et lis intégralement [la documentation biscuit](https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/biscuit/README.md), le [README du projet](https://github.com/Gamer92000/echo-dot-assist) et les limitations de sécurité.
- Le projet indique un firmware de référence Fire OS 6574.1 (NS65741) pour biscuit ; le guide du développeur contient le fichier exact et le SHA-256 correspondant. Ne remplace jamais un fichier par une autre version en le renommant. Ce firmware de référence ne signifie pas que toutes les versions actuellement installées peuvent être déverrouillées.
- Si tu as décidé de convertir un Echo de test, garde-le hors ligne et ne le configure pas via l'application Alexa avant la procédure : une mise à jour automatique peut fermer le chemin de déverrouillage. Si tu ne le convertis pas, conserve son fonctionnement officiel et ses mises à jour normales.
- Sauvegarde ce que tu peux sauvegarder. Note précisément le modèle, la version connue et la méthode de récupération. La procédure peut effacer les données ; la possibilité de revenir à l'état initial n'est jamais garantie.
- Sur le PC Linux, lis les étapes avant toute écriture. Si tu utilises une clé Live, garde les fichiers de travail sur un support persistant, pas seulement en mémoire.

Télécharge le vrai dépôt, puis examine l'installation en mode aperçu (sans brancher l'Echo pour commencer) :

```bash
git clone https://github.com/Gamer92000/echo-dot-assist.git
cd echo-dot-assist
git rev-parse HEAD
bash scripts/setup.sh biscuit --dry-run
```

Conserve l'identifiant de commit affiché. Le mode `--dry-run` est documenté pour présenter les commandes et vérifier les fichiers, pas pour flasher l'enceinte. Lis le script avant de l'exécuter, même en aperçu.

### Procédure guidée (uniquement après validation de la compatibilité)

Le constructeur du projet détaille un parcours spécifique par modèle. Pour biscuit, la procédure guidée comporte des arrêts où le propriétaire doit agir manuellement. Elle peut effacer l'appareil.

1. Confirme que tu as bien une unité RS03QR de test, un PC Linux avec USB direct et le firmware exact demandé par la documentation.
2. Lis le fil officiel de référence cité par le mainteneur dans la [page biscuit](https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/biscuit/README.md#unlock-public-from-r0rt1z2). Le déverrouillage et le passage en mode root sont des étapes manuelles spécifiques. Ne les délègue pas à un agent IA ni à un script improvisé. Ne lance aucun outil de déverrouillage non prévu pour ton modèle.
3. Après avoir étudié les conditions et accepté le risque, lance le programme d'installation fourni par le projet :

```bash
bash scripts/setup.sh biscuit
```

4. Lis chaque écran avant de confirmer. Le programme indique les outils requis, le fichier firmware exact à obtenir, le moment où il faut connecter l'USB et où il faut réaliser les étapes manuelles du guide biscuit. Si un contrôle échoue, arrête-toi ; ne saute pas une étape pour passer à la suivante.
5. Après le déverrouillage, l'installation utilise le firmware de référence, vérifie la version et l'état de l'appareil, puis installe la version du projet correspondant à son matériel. Le programme peut télécharger une version construite par GitHub et contrôler sa signature.
6. Configure le Wi-Fi privé seulement lorsque le programme le demande. Garde l'enceinte reliée par USB durant l'installation jusqu'à confirmation de fin.
7. Conserve les données de récupération et la clé de mise à jour générée (`secrets/update.key`) dans un emplacement sûr, hors dépôt Git. Ne publie aucun journal contenant un mot de passe, une adresse privée ou un secret.

Sur Windows : l'installation après déverrouillage est documentée avec **Git Bash**, ADB et Python. Consulte [les étapes Windows du projet](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/WINDOWS.md). Cela ne signifie pas qu'un Echo verrouillé peut être converti intégralement sous Windows en un clic.

**Ne réutilise pas les commandes biscuit pour un autre Echo.** Chaque modèle a son propre dossier et sa propre procédure. Les modèles qui exigent une intervention matérielle sont réservés à des utilisateurs expérimentés.

## 7. Connecter l'enceinte à Home Assistant

Une fois l'installation terminée, en mode ESPHome (mode par défaut du projet) :

1. L'Echo doit rejoindre le réseau local et Home Assistant doit être joignable.
2. Ouvre **Paramètres → Appareils et services**. L'Echo devrait apparaître parmi les appareils découverts.
3. Ajoute cet appareil ESPHome, puis renomme-le avec un nom reconnaissable, par exemple « Echo Salon ».
4. Dans sa configuration, choisis l'assistant vocal déjà testé (« Claude Maison » ou « IA locale »). Assure-toi que l'appairage et le chiffrement sont correctement établis.
5. Vérifie le fonctionnement du microphone, du volume, du mot de réveil et du haut-parleur.
6. Prononce une commande simple, puis une question générale. Contrôle le résultat dans Home Assistant.

Si la détection automatique ne fonctionne pas, consulte la [documentation ESPHome](https://www.home-assistant.io/integrations/esphome/) et le [wiki echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist/wiki) avant de tenter une configuration manuelle. Le projet documente le service ESPHome de l'Echo sur le port 26053, différent du port habituel d'ESPHome. Ne rends pas ce port public.

## 8. Tests à faire avant de l'utiliser au quotidien

| Test | Résultat attendu |
| --- | --- |
| « Alexa, quelle heure est-il ? » | Réponse audible et cohérente |
| « Explique-moi ce qu'est l'intelligence artificielle » | Réponse de l'agent de conversation configuré |
| « Allume la lampe de test » | Confirmation physique et état Home Assistant à jour |
| « Éteins la lampe de test » | Action inverse vérifiée |
| Mot de réveil prononcé à distance raisonnable | Détection fiable, pas de déclenchements abusifs |
| Bouton micro coupé | Aucune nouvelle capture ; vérifier sur son propre modèle |
| Serveur indisponible | Pas d'action inattendue, pas de fausse confirmation |
| Coupure Internet (seulement après installation) | Les commandes choisies restent disponibles si toute la chaîne est locale |

Si tu testes un service cloud, la dernière vérification ne doit pas être interprétée comme un échec de l'Echo : Claude et OpenAI nécessitent Internet. Pour vérifier quel agent répond, consulte le détail de la demande dans les outils de diagnostic d'Assist, plutôt que de te fier au seul résultat.

## 9. Confidentialité, sécurité et dépannage

- Garde l'Echo converti sur un réseau privé, si possible un segment IoT dédié dont l'accès vers Home Assistant est limité aux communications nécessaires. Ne connecte pas un appareil modifié non audité à un réseau professionnel ou public.
- Le projet prévoit un pare-feu et des mises à jour signées, mais cela ne prouve pas une protection parfaite : le code n'est pas audité. Avant association, le service peut accepter des connexions locales ; réalise-la rapidement sur un réseau de confiance et vérifie le chiffrement après l'ajout.
- Désactive l'exposition automatique de nouveaux appareils à Assist. Retire chauffage, cuisinière, portes, portail, serrures, alarmes, caméras ou équipements sensibles de la liste accessible par l'IA. Pour commencer, une seule lampe est suffisante. Ne confie jamais une fonction de sécurité ou d'urgence à ce projet.
- Une voix n'est pas une authentification fiable d'une personne. Toute personne entendue par le micro peut appeler l'assistant. Ne lui donne ni secrets ni accès administrateur.
- Si tu utilises une API cloud, le texte et selon la configuration d'autres données nécessaires à la demande peuvent être transmis au fournisseur. Consulte sa politique de confidentialité. Si tu privilégies la vie privée, reste sur une chaîne locale et vérifie réellement l'absence de dépendance cloud.
- Surveille les mises à jour du projet ; privilégie les versions stables et la documentation de ton modèle. L'Echo modifié n'a plus le cycle normal de support Amazon.

| Problème | Vérification conseillée |
| --- | --- |
| Modèle ou firmware non reconnu | Arrête l'installation ; consulte la page spécifique |
| Echo non détecté par USB | Vérifie câble de données, port direct et dépendances ; ne force pas le flash |
| Échec de la procédure | Relève l'étape et le journal local du programme, retire les secrets avant de partager |
| Echo non détecté dans Home Assistant | Vérifie le réseau privé, le serveur Assist, la découverte ESPHome et le chiffrement |
| Micro détecté mais aucune réponse | Teste Assist sur téléphone, vérifie la langue et l'agent |
| Réponse textuelle sans son | Vérifie Piper/TTS, volume, accès de l'Echo à l'URL locale de Home Assistant |
| Claude ou OpenAI ne répond pas | Vérifie l'accès à l'API, sa clé, les quotas et la disponibilité |
| Ollama trop lent | Réduis la taille du modèle ou choisis un ordinateur plus puissant |

Le projet contient une section [retour au système d'origine](https://github.com/Gamer92000/echo-dot-assist#undo-it). Une réinitialisation de hassmic n'est pas nécessairement un retour complet au firmware d'Amazon. Suis la procédure de récupération de ton modèle et ne suppose pas qu'elle fonctionnera sur une enceinte bloquée.

Documentation de sécurité : [SECURITY.md](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/SECURITY.md) · [Exposer les entités à Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/).

## 10. Prompt à copier dans Claude ou ChatGPT avant de commencer

```text
Aide-moi à évaluer si mon ancienne enceinte Echo peut devenir un satellite vocal
de Home Assistant avec le projet communautaire Gamer92000/echo-dot-assist.

Mon modèle exact (étiquette sous l'appareil) : [RÉFÉRENCE]
Firmware actuellement connu : [VERSION OU INCONNU]
PC : [SYSTÈME]
Home Assistant : [VERSION OU PAS ENCORE INSTALLÉ]

1. Vérifie la documentation actuelle du projet pour mon modèle et mon firmware.
2. Explique les prérequis et les risques. Ne suppose pas que le firmware est compatible.
3. Guide-moi d'abord pour tester Assist sur mon téléphone avec une seule lampe.
4. Compare Claude, OpenAI et Ollama (coût, confidentialité et matériel).
5. Prépare une liste de vérification avant toute modification de l'Echo.
6. Indique la page officielle du modèle et son mode aperçu. N'exécute aucune
   commande de déverrouillage, de root, de flash ou d'effacement à ma place.
7. Arrête-toi à chaque étape risquée tant que je n'ai pas vérifié le résultat.
8. N'expose aucun service à Internet et n'utilise jamais de clé API dans le chat.

Si mon modèle n'est pas pris en charge, propose Assist sur téléphone ou un
satellite compatible sans modification du firmware.
```

## Liens à garder

- Projet du Reel : https://github.com/Gamer92000/echo-dot-assist
- Liste des modèles : https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/MODELS.md
- Echo Dot 2 RS03QR : https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/biscuit/README.md
- Installation Home Assistant : https://www.home-assistant.io/installation/
- Assist : https://www.home-assistant.io/voice_control/
- Assistant vocal local : https://www.home-assistant.io/voice_control/voice_remote_local_assistant/
- Claude : https://www.home-assistant.io/integrations/anthropic/
- OpenAI : https://www.home-assistant.io/integrations/openai_conversation/
- Ollama : https://www.home-assistant.io/integrations/ollama/

**À retenir :** teste d'abord Home Assistant et le moteur de conversation sur ton téléphone. Si tout marche et que ton Echo est compatible, décide ensuite si tu veux le convertir. Le projet est indépendant d'Amazon, d'Anthropic et d'OpenAI ; aucune compatibilité ou réussite n'est garantie.

---

**Merci d'avoir commenté ALEXA !** 🤖

Abonne-toi à **Avancées technologiques** pour plus de guides pratiques.

*Mulango IA*
