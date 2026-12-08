# Ton Wi-Fi rame ? Diagnostic pas à pas avec Claude

Par **Mulango IA · Avancées technologiques**  
*Mise à jour : 8 décembre 2026*

Avant de changer de box ou d’appeler ton opérateur, vérifie si le problème vient de la connexion Internet, de la couverture Wi-Fi ou des réglages radio. Claude peut t’aider à interpréter les mesures et à préparer un essai. **Tu gardes la main : tu consultes ta box, tu valides chaque changement et tu refais le test.** Ce guide concerne seulement un réseau que tu possèdes ou que tu es autorisé à administrer.

## 1. Mesure le débit avant de toucher aux réglages

1. Avec le même appareil et le même outil de test, fais deux ou trois mesures près de la box, puis dans la pièce où le Wi-Fi rame. Au besoin, note la bande utilisée et reporte les valeurs médianes.
2. Mets en pause les téléchargements et garde, si possible, le même serveur de test. Note le débit descendant et montant en **Mb/s**, ainsi que la latence en **ms**.
3. Si tu peux, fais aussi le test **en Ethernet** sur la box et coupe le Wi-Fi de l’appareil pendant ce test. C’est un point de comparaison, pas une garantie d’atteindre le débit de ton abonnement.

**Comment lire le résultat :** si le débit est bon près de la box et chute dans une seule pièce, commence par la couverture (distance, murs, placement de la box). Si plusieurs appareils sont lents même en Ethernet, vérifie l’état du service auprès de ton opérateur avant d’accuser le Wi-Fi. Si un seul appareil est touché partout, compare-le à un deuxième appareil avant de modifier la box.

[Microsoft : Wi-Fi et configuration de votre domicile](https://support.microsoft.com/fr-fr/windows/experience/connectivity-networking/wi-fi-and-your-home-layout)

## 2. Vérifie la bande, le canal et la largeur

Ouvre **toi-même** l’app ou l’interface d’administration indiquée par ton opérateur ou le fabricant. Dans la rubrique Wi-Fi, note les réglages présents, sans rien modifier pour l’instant.

| À relever | Comment l’interpréter |
| --- | --- |
| Bande : 2,4 GHz ou 5 GHz, éventuellement 6 GHz | Le 2,4 GHz porte généralement plus loin. Le 5 GHz offre souvent plus de débit à courte distance, avec un appareil compatible. |
| Canal actuel et mode Auto ou Manuel | Si ton routeur ou ton outil Wi-Fi affiche l’occupation radio, note uniquement les **canaux visibles** et leur encombrement. Deux réseaux proches sur un même canal peuvent partager le temps d’antenne; leur simple présence ne prouve pas la cause du ralentissement. Ne te connecte pas aux réseaux voisins. |
| Largeur du canal : Auto, 20, 40, 80 MHz… | Plus large ne veut pas toujours dire plus rapide. Comme point de départ, Apple recommande 20 MHz sur le 2,4 GHz et Auto ou toutes les largeurs prises en charge sur le 5/6 GHz. Suis les options et recommandations adaptées à ta box. |
| Réglages anciens ou par défaut | Ne change pas un réglage juste parce qu’il est ancien ou automatique. Pour le canal, Auto est un bon premier choix si ton routeur le gère correctement. Vérifie la documentation de l’opérateur avant de fixer un canal manuel. |

[Apple : réglages recommandés pour les routeurs Wi-Fi](https://support.apple.com/fr-fr/102766)

## 3. Donne uniquement des données anonymisées à Claude

Tu peux coller tes relevés dans **Claude ou Claude Code**. Cet usage ne nécessite pas de connecter l’IA à ta box, de lui accorder des outils ou de lui donner des identifiants. Ne partage ni mot de passe Wi-Fi ou admin, ni QR code de connexion, ni copie brute des réglages : note les valeurs utiles à la main. Si tu donnes un exemple d’appareil, utilise un nom générique comme « Téléphone A », sans adresse IP ni MAC.

**Prompt prêt à copier :**

```text
Aide-moi à diagnostiquer la lenteur de mon Wi-Fi domestique.
Travaille uniquement avec les mesures anonymisées ci-dessous. N’accède
à aucun équipement ou réseau, n’exécute aucune commande et ne modifie rien.

Près de la box : [descendant / montant en Mb/s, latence en ms]
Dans la pièce concernée : [descendant / montant, latence]
Ethernet si disponible : [descendant / montant, latence]
Bande active : [...]
Canal actuel (Auto ou Manuel) : [...]
Canaux voisins visibles et encombrement (sans nom de réseau) : [...]
Largeur du canal : [...]
Symptômes : [pièce, appareils concernés, horaires, coupures]

1. Distingue les indices de couverture, d’encombrement radio et de
   lenteur Internet. Dis ce qui reste inconnu.
2. Propose un seul test à la fois. Si tu proposes de modifier un
   réglage, montre l’ancienne valeur, la valeur proposée, pourquoi
   tu l’essaierais, le risque de coupure et comment annuler le changement.
3. Attends mon accord avant que j’applique moi-même un réglage.
4. Indique comment comparer le débit, la latence et la stabilité avant
   et après. Si les mesures ne justifient aucun changement, dis-le.
```

## 4. Valide un seul changement, puis fais le test avant/après

Note l’ancienne valeur et vérifie que tu sais la rétablir. Fais le test à un moment où une courte coupure n’est pas gênante. Si tu changes le canal ou la largeur de bande, garde les autres options identiques. Refais les mêmes mesures au même endroit, sur le même appareil, dans des conditions aussi proches que possible. Vérifie que tes appareils habituels se reconnectent. Si la connexion devient moins stable ou si le gain n’est pas reproductible, rétablis le réglage précédent.

| Lieu et bande | Avant : débit / latence | Après : débit / latence | Coupures ou stabilité |
| --- | --- | --- | --- |
| Près de la box | … | … | … |
| Pièce où ça rame | … | … | … |
| Ethernet (si possible) | … | … | … |

## 5. Regarde qui est connecté à ta box

Dans l’app ou l’interface officielle, cherche **Appareils connectés**, **Clients** ou **Réseau local**. Vérifie, si l’interface le permet, si l’entrée est active ou seulement présente dans l’historique. Un nom inconnu peut désigner une télé, une imprimante, un invité ou un téléphone qui utilise une adresse Wi-Fi privée. Pour lever le doute, coupe puis rallume le Wi-Fi sur **l’un de tes propres appareils** et actualise la liste. Ne bloque rien sur la seule base d’un nom inconnu. Si tu as des raisons de penser qu’un appareil non autorisé est réellement connecté, change le mot de passe Wi-Fi depuis l’interface officielle et reconnecte tes appareils de confiance.

[Google : exemple de liste des appareils sur Nest Wifi](https://support.google.com/googlehome/answer/6263633?hl=fr) · [Apple : adresses Wi-Fi privées](https://support.apple.com/fr-fr/102509)

**À retenir :** mesure d’abord, compare les options, ne change qu’un réglage à la fois et vérifie le résultat. Un bon diagnostic compte plus qu’une promesse de « réparer le Wi-Fi tout seul ».

**@avanceestechnologiques**
