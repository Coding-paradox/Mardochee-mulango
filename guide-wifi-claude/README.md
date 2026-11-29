# Guide : accélérer et sécuriser ton Wi-Fi avec Claude, en 6 étapes

Un guide offert par la page **Avancées Technologiques** (@avanceestechnologiques), par Mardochée Mulango, MARILTECH.

Tu as commenté **WIFI** ? Voici la méthode complète, avec les textes prêts à copier pour que **Claude** analyse ton Wi-Fi, trouve ce qui le ralentit, le règle et chasse les appareils inconnus.

> **Soyons honnêtes :** le gain dépend de ta box et de ton abonnement. Si ton Wi-Fi est mal réglé, tu peux gagner beaucoup ; s'il est déjà bien réglé, le gain sera faible. Aucun réglage ne dépassera la vitesse de ton abonnement internet.

---

## Sommaire

1. [Ce qu'il te faut](#ce-quil-te-faut)
2. [Étape 1 : connecter Claude à ta box](#étape-1--connecter-claude-à-ta-box)
3. [Étape 2 : mesurer ta vitesse « avant »](#étape-2--mesurer-ta-vitesse--avant-)
4. [Étape 3 : trouver les applis qui consomment tout](#étape-3--trouver-les-applis-qui-consomment-tout)
5. [Étape 4 : les voisins qui se battent sur ton canal](#étape-4--les-voisins-qui-se-battent-sur-ton-canal)
6. [Étape 5 : appliquer les réglages et mesurer « après »](#étape-5--appliquer-les-réglages-et-mesurer--après-)
7. [Étape 6, l'astuce : protéger ta vie privée](#étape-6-lastuce--protéger-ta-vie-privée)
8. [Les règles de sécurité](#les-règles-de-sécurité)
9. [Sans Claude Code : la version manuelle](#sans-claude-code--la-version-manuelle)

---

## Ce qu'il te faut

- Un **ordinateur connecté à ton Wi-Fi** (Windows, Mac ou Linux).
- **Claude Code** installé (avec un abonnement Claude Pro ou Max). C'est lui qui peut lancer des commandes sur ton ordinateur.
- L'**adresse de ta box** (souvent `192.168.1.1` ou `192.168.0.1`) et son **mot de passe administrateur** (souvent écrit sous la box).
- **Ton propre réseau** : ne fais ceci que sur un Wi-Fi qui t'appartient.

Ouvre Claude Code dans un dossier vide, puis suis les étapes. Claude te demandera la permission avant chaque commande : lis et accepte une par une.

---

## Étape 1 : connecter Claude à ta box

```
Trouve l'adresse de ma box internet sur mon réseau (la passerelle par défaut) et dis-moi comment accéder à sa page d'administration. Ne change encore aucun réglage.
```

Claude trouve ta box (par exemple « Box trouvée : 192.168.1.1 »). Pour aller plus loin, il te demandera d'ouvrir la page de la box ou de lui donner son modèle.

---

## Étape 2 : mesurer ta vitesse « avant »

```
Fais un test de vitesse de ma connexion (descendant, montant et ping) et garde les résultats comme référence « AVANT ».
```

Note les trois chiffres. Ils serviront à comparer à la fin.

---

## Étape 3 : trouver les applis qui consomment tout

```
Montre-moi les applications et processus de cet ordinateur qui utilisent le plus le réseau en ce moment, avec leur débit. Explique lesquels je peux fermer ou limiter sans risque.
```

Souvent coupables : synchronisation cloud, mises à jour automatiques, vidéos en arrière-plan, téléchargements oubliés.

---

## Étape 4 : les voisins qui se battent sur ton canal

```
Analyse les réseaux Wi-Fi autour de moi : sur quels canaux sont-ils, et combien partagent le même canal que mon Wi-Fi ? Recommande-moi le canal le moins encombré, en 2,4 GHz et en 5 GHz.
```

Si 4 réseaux voisins sont sur le même canal que toi, ils se gênent. Changer de canal dans la page de ta box est souvent le réglage le plus efficace.

---

## Étape 5 : appliquer les réglages et mesurer « après »

```
Fais-moi la liste des réglages à changer pour accélérer mon Wi-Fi (canal, bande 5 GHz, largeur de canal, emplacement de la box, mises à jour), avec la raison de chacun. Guide-moi pour les appliquer un par un dans la page de ma box, puis refais le test de vitesse et compare AVANT / APRÈS dans un tableau.
```

Les réglages qui aident le plus en général :
- **passer en 5 GHz** quand tu es près de la box (plus rapide, moins encombré) ;
- **choisir un canal libre** ;
- **mettre à jour le logiciel (firmware) de la box** ;
- **placer la box en hauteur, au centre**, loin des murs épais et du micro-ondes ;
- **redémarrer la box** de temps en temps.

---

## Étape 6, l'astuce : protéger ta vie privée

```
Montre-moi tous les appareils connectés à mon Wi-Fi (nom, adresse IP, adresse MAC, fabricant) et signale ceux que tu ne reconnais pas.
```

Ensuite, coche les appareils qui sont à toi (ton téléphone, ton ordinateur, ta TV...). Pour les appareils inconnus :

```
Guide-moi pour bloquer ces appareils inconnus dans ma box, puis pour changer le mot de passe Wi-Fi et passer le chiffrement en WPA2 ou WPA3.
```

Un appareil inconnu peut être celui d'un voisin qui utilise ta connexion, et qui la ralentit. Changer le mot de passe déconnecte tout le monde : tu reconnectes ensuite seulement tes appareils.

---

## Les règles de sécurité

- **Uniquement ton réseau.** Analyser ou bloquer des appareils sur un réseau qui n'est pas à toi est interdit.
- **Lis chaque commande** avant d'accepter dans Claude Code.
- **Sauvegarde la configuration** de ta box avant de changer quoi que ce soit (option « Sauvegarder / Exporter la configuration » dans la box).
- **Ne publie jamais** ton mot de passe Wi-Fi ou celui de ta box, même dans une capture d'écran.
- En cas de problème, un **redémarrage** ou une **réinitialisation** de la box remet les réglages d'usine.

---

## Sans Claude Code : la version manuelle

Tu n'as pas Claude Code ? Utilise Claude (ou un autre assistant) dans le chat :

```
Je veux accélérer mon Wi-Fi. Ma box est un [modèle de ta box]. Guide-moi étape par étape : trouver la page d'administration, choisir le bon canal, activer le 5 GHz, mettre à jour le firmware et voir les appareils connectés.
```

Et pour le test de vitesse, utilise simplement un site de test de débit avant et après les réglages.

---

**Ce guide t'a aidé ?** Abonne-toi à **Avancées Technologiques** sur Facebook pour plus de guides IA et tech chaque semaine, et partage ce lien à un ami dont le Wi-Fi rame.
