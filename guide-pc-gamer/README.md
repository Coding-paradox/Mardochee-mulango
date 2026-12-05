# Checklist : monter ton premier PC gamer sans rien casser

Un guide offert par la page **Avancées Technologiques** (@avanceestechnologiques), par Mardochée Mulango, MARILTECH.

Tu as commenté **PC** ? Voici la checklist complète, étape par étape, avec les erreurs à éviter. Imprime-la ou garde-la ouverte sur ton téléphone pendant le montage.

---

## Sommaire

1. [Avant de commencer](#avant-de-commencer)
2. [Les 8 pièces](#les-8-pièces)
3. [Les outils](#les-outils)
4. [Le montage, étape par étape](#le-montage-étape-par-étape)
5. [Le premier démarrage](#le-premier-démarrage)
6. [Les 10 erreurs les plus fréquentes](#les-10-erreurs-les-plus-fréquentes)
7. [Ça ne démarre pas ? Les solutions](#ça-ne-démarre-pas--les-solutions)

---

## Avant de commencer

- [ ] Vérifie la **compatibilité** des pièces : le processeur et la carte mère doivent avoir le même socket (par exemple AM5 avec AM5), et la RAM doit être du bon type (DDR4 ou DDR5, selon la carte mère).
- [ ] Vérifie que la **carte graphique rentre dans le boîtier** (longueur en mm) et que l'**alimentation est assez puissante** (au moins 650 W pour un PC gamer milieu de gamme, plus pour les grosses cartes graphiques).
- [ ] Travaille sur une **table dégagée**, pas sur un tapis ni une moquette.
- [ ] **Décharge l'électricité statique** : touche une partie métallique non peinte (un radiateur, le châssis du boîtier) avant de manipuler les pièces.
- [ ] Garde **le manuel de la carte mère** à portée de main : c'est lui qui dit où va chaque câble.

---

## Les 8 pièces

| N° | Pièce | Son rôle |
|---|---|---|
| 1 | Carte mère | Relie toutes les pièces entre elles |
| 2 | Processeur (CPU) | Le cerveau du PC |
| 3 | Mémoire RAM | La mémoire de travail rapide |
| 4 | SSD M.2 | Le stockage (Windows, jeux, fichiers) |
| 5 | Alimentation | Fournit le courant à tout le PC |
| 6 | Refroidissement (ventirad ou watercooling) | Empêche le processeur de surchauffer |
| 7 | Carte graphique (GPU) | Calcule les images des jeux |
| 8 | Boîtier | Protège et ventile l'ensemble |

---

## Les outils

- [ ] Un tournevis cruciforme (PH2), si possible aimanté
- [ ] Des colliers ou attaches pour ranger les câbles
- [ ] Une lampe ou la lampe de ton téléphone
- [ ] De la pâte thermique, si elle n'est pas déjà appliquée sur le refroidissement

---

## Le montage, étape par étape

### 1. La carte mère, hors du boîtier
- [ ] Pose la carte mère **à plat sur sa propre boîte**, pas sur le sachet argenté.

### 2. Le processeur
- [ ] Soulève le levier (ou le cadre) du socket.
- [ ] **Aligne le petit triangle doré** du processeur avec celui du socket.
- [ ] Pose-le **sans forcer** : il doit tomber tout seul à sa place.
- [ ] Rabaisse le levier. Une légère résistance est normale.

### 3. La RAM
- [ ] Avec **2 barrettes**, utilise le **2e et le 4e emplacement** (souvent notés A2 et B2). Vérifie dans le manuel.
- [ ] Ouvre les clips, aligne l'encoche de la barrette, puis appuie fermement des deux côtés jusqu'au **clic**.
- [ ] Résultat : la RAM fonctionne en **dual channel**, avec deux fois plus de bande passante.

### 4. Le SSD M.2
- [ ] Retire le dissipateur du port M.2, s'il y en a un.
- [ ] Insère le SSD **incliné** (environ 30°), puis abaisse-le.
- [ ] Fixe-le avec **une seule vis** (ou le clip fourni).

### 5. La carte mère dans le boîtier
- [ ] Vérifie que les **entretoises** du boîtier correspondent aux trous de la carte mère.
- [ ] Mets en place la **plaque arrière (I/O shield)** si elle n'est pas intégrée à la carte mère.
- [ ] Descends la carte mère bien à plat et visse-la.

### 6. L'alimentation
- [ ] Glisse-la en bas du boîtier, **ventilateur vers la grille du dessous**.
- [ ] Branche le **24 broches** sur la carte mère (sur le côté droit).
- [ ] Branche le **8 broches CPU** en haut à gauche de la carte mère.

### 7. Le refroidissement
- [ ] Si la pâte n'est pas pré-appliquée : une **petite goutte (ou une croix) de pâte thermique** au centre du processeur. La pression l'étale toute seule. N'en mets pas trop.
- [ ] **Retire le film plastique** sous le refroidissement.
- [ ] Fixe le watercooling (radiateur en haut du boîtier) ou le ventirad.
- [ ] Branche son câble sur la prise **CPU_FAN** (et la pompe sur **AIO_PUMP** ou **PUMP_FAN** si elle existe).

### 8. Les petits câbles du boîtier
- [ ] **F_PANEL** : bouton d'allumage, reset et voyants. Suis le schéma du manuel, broche par broche.
- [ ] **USB 3** (gros connecteur 19 broches) et **USB-C** de façade.
- [ ] **HD_AUDIO** : en bas à gauche de la carte mère.
- [ ] **Ventilateurs** : sur les prises SYS_FAN ou CHA_FAN, ou sur un hub.
- [ ] **Éclairage ARGB** : sur le port **5 V à 3 broches**. Jamais sur le 12 V à 4 broches : tu grillerais les LED.

### 9. La carte graphique
- [ ] Retire les caches métalliques à l'arrière du boîtier.
- [ ] Insère-la dans le **port PCIe le plus proche du processeur**, jusqu'au clic.
- [ ] Visse-la à l'arrière du boîtier.
- [ ] Branche **son propre câble d'alimentation** (PCIe 8 broches ou 12V-2x6). Il ressemble au câble du processeur : **ne les inverse jamais**.

### 10. La finition
- [ ] Range les câbles derrière la carte mère.
- [ ] Vérifie le **sens de l'air** : l'air frais entre par l'avant, l'air chaud sort par l'arrière et le haut.
- [ ] Branche le câble secteur et mets l'interrupteur de l'alimentation sur **I**.

---

## Le premier démarrage

- [ ] Branche l'écran **sur la carte graphique**, pas sur la carte mère. C'est l'erreur la plus fréquente du premier PC.
- [ ] Allume le PC et entre dans le **BIOS** (touche **Suppr** ou **F2** au démarrage).
- [ ] Vérifie que le processeur, la RAM et le SSD sont bien détectés.
- [ ] Active le profil **XMP** (Intel) ou **EXPO** (AMD) : ta RAM passe à sa vraie vitesse. Sans ça, elle tourne bien plus lentement que ce que tu as payé.
- [ ] Installe **Windows** depuis une clé USB, puis les **pilotes** de la carte graphique (site de NVIDIA, AMD ou Intel).
- [ ] Vérifie les **températures** avec un logiciel gratuit comme HWMonitor.

---

## Les 10 erreurs les plus fréquentes

1. Brancher l'écran sur la carte mère au lieu de la carte graphique.
2. Oublier le **8 broches CPU** : le PC ne démarre pas.
3. Laisser le **film plastique** sous le refroidissement : surchauffe immédiate.
4. Forcer le processeur dans le socket : broches tordues.
5. Mettre la RAM dans les mauvais emplacements : pas de dual channel.
6. Ne pas enfoncer la RAM jusqu'au clic : écran noir.
7. Brancher l'éclairage ARGB 5 V sur le 12 V : LED grillées.
8. Inverser le câble CPU et le câble de la carte graphique.
9. Oublier d'activer **XMP / EXPO** dans le BIOS.
10. Ventilateurs montés dans le mauvais sens : le PC chauffe.

---

## Ça ne démarre pas ? Les solutions

| Problème | Ce qu'il faut vérifier |
|---|---|
| Rien ne s'allume | Interrupteur de l'alimentation sur I, câble secteur, câble F_PANEL (bouton power) |
| Les ventilateurs tournent mais l'écran reste noir | Écran branché sur la carte graphique ? RAM enfoncée jusqu'au clic ? 8 broches CPU branché ? |
| Un voyant rouge ou orange reste allumé sur la carte mère | Il indique la pièce en cause : CPU, DRAM, VGA ou BOOT. Vérifie cette pièce en priorité. |
| Le PC redémarre en boucle | Réinitialise le BIOS (retire la pile 30 secondes) puis retente, RAM seule dans un emplacement |
| Le PC chauffe beaucoup | Film plastique retiré ? Pâte thermique ? Ventilateurs dans le bon sens ? |

En cas de doute, retire tout ce qui n'est pas indispensable (2e barrette, SSD supplémentaires, éclairage) et redémarre avec le minimum : processeur, une barrette de RAM, carte graphique, alimentation.

---

**Ce guide t'a aidé ?** Abonne-toi à **Avancées Technologiques** sur Facebook pour plus de guides tech chaque semaine, et partage ce lien à un ami qui veut monter son PC.
