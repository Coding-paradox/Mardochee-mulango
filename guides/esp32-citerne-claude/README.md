# 💧 CITERNE : donne un cerveau à ta maison avec un ESP32 et Claude

**Par Avancées technologiques (MARILTECH)** · Vérifié le 26 décembre 2026

L'eau revient à 3 h du matin et ta citerne déborde ? Une petite carte à quelques dollars peut mesurer le niveau, sentir une fuite, remarquer une coupure de courant, et faire sonner ton téléphone.

> ⚠️ **À lire d'abord.** Le fichier `citerne.yaml` a été accepté par le vérificateur officiel ESPHome 2026.12.2. Nous n'avons **pas encore testé le montage réel**. Fais tes essais avec un seau d'eau avant de l'installer.

## 🛑 Sécurité

- **Ne touche jamais au 220 V.** Tout ce guide fonctionne en 5 V et 3,3 V. Pour une pompe, une vanne ou le tableau électrique, appelle un électricien.
- Mets la carte dans une boîte étanche, loin de l'eau. Seuls les capteurs vont près de l'eau.
- Garde ton robinet flotteur : ce montage **prévient**, il ne ferme pas l'eau.

## 🛒 Les pièces

| Pièce | À quoi ça sert | Prix indicatif |
| --- | --- | --- |
| Carte ESP32 DevKit (WROOM-32) | Le cerveau, avec le Wi-Fi | 4 à 13 $ selon le vendeur |
| Capteur à ultrasons étanche JSN-SR04T | Niveau de l'eau | à vérifier chez ton vendeur |
| Capteur d'eau avec sortie « DO » | Fuite au sol | à vérifier |
| Batterie externe (power bank) | Continuer pendant la coupure | à vérifier |
| Vieux chargeur USB 5 V | Savoir si le courant est là | récupération |
| Résistances : 1 kΩ, 2 kΩ, 10 kΩ, 20 kΩ | Protéger la carte | à vérifier |
| Fils et plaque d'essai | Relier sans souder | à vérifier |

Il faut aussi un **petit ordinateur allumé en permanence** pour Home Assistant : Raspberry Pi, mini PC ou vieux PC. Le téléphone affiche les alertes, mais il ne peut pas remplacer cet ordinateur.

## 🔌 Les branchements

| Capteur | Broche du capteur | Broche de l'ESP32 |
| --- | --- | --- |
| Ultrasons | VCC | 5V (VIN) |
| Ultrasons | GND | GND |
| Ultrasons | TRIG | GPIO25 |
| Ultrasons | ECHO | GPIO26, **à travers 1 kΩ**, puis 2 kΩ entre GPIO26 et GND |
| Eau au sol | VCC | 3V3 |
| Eau au sol | GND | GND |
| Eau au sol | DO | GPIO27 |
| Chargeur USB (5 V) | + 5 V | GPIO33, **à travers 10 kΩ**, puis 20 kΩ entre GPIO33 et GND |
| Chargeur USB (5 V) | – | GND |

**Pourquoi les résistances ?** Les broches de l'ESP32 supportent 3,3 V. Sans elles, le 5 V peut griller la carte.

**Le capteur à ultrasons** se fixe sous le couvercle et regarde l'eau bien droit. Il voit mal ce qui est trop près : laisse au moins 25 à 30 cm entre lui et l'eau quand la citerne est pleine.

**Mesures bizarres ?** Certaines copies (AJ-SR04M, SR04M-2) ne répondent pas comme le JSN-SR04T d'origine. ESPHome a un réglage à part pour elles : https://esphome.io/components/sensor/jsn_sr04t/

**Pendant une coupure**, l'alerte n'arrive que si la carte, la box Wi-Fi et l'ordinateur Home Assistant sont tous sur batterie.

## 🧠 Mettre le programme dans la carte

1. Installe **Home Assistant** sur le petit ordinateur : https://www.home-assistant.io/installation/
2. Dans Home Assistant, installe **ESPHome Device Builder**.
3. Crée un nouvel appareil, puis colle le contenu de [`citerne.yaml`](./citerne.yaml).
4. Dans les « Secrets » d'ESPHome, écris `wifi_ssid`, `wifi_password`, `api_key` et `ota_password`. Ne les publie jamais.
5. Mesure ta citerne et change `distance_vide` et `distance_pleine` en haut du fichier.
6. Branche la carte en USB et clique sur **Install**.
7. Accepte la carte dans Home Assistant, puis installe l'application **Home Assistant** sur ton téléphone.

## 💬 Les messages à copier dans Claude

**1. Adapter le programme à ta citerne**

```text
Voici mon fichier ESPHome pour une carte ESP32 : [colle citerne.yaml].
Ma citerne fait [150] cm de haut. Mon capteur à ultrasons est un [JSN-SR04T], fixé sous le couvercle.
Adapte les distances, explique-moi chaque changement en français simple, et dis-moi ce que je dois vérifier avant de brancher.
```

**2. Faire sonner le téléphone à 90 %**

```text
Écris une automatisation Home Assistant en YAML.
Quand « Niveau citerne » dépasse 90 % pendant 30 secondes, envoie une notification à mon téléphone avec le message « Citerne à 90 %, ferme le robinet ».
Ne la renvoie pas avant que le niveau soit redescendu sous 80 %.
Demande-moi d'abord le nom exact de mes entités.
```

**3. Alerte fuite et coupure de courant**

```text
Écris deux automatisations Home Assistant :
1) si « Fuite d'eau » passe à mouillé, envoie une notification prioritaire qui sonne même la nuit ;
2) si « Courant » s'éteint, préviens-moi, puis préviens-moi aussi quand il revient.
Explique où coller chaque texte. Dis-moi aussi ce qui doit rester sur batterie.
```

**4. Quand ça ne marche pas**

```text
Mon capteur affiche [valeur ou message d'erreur]. Voici le journal ESPHome : [colle le journal, sans mot de passe].
Donne-moi les 3 causes les plus probables et un test simple pour chacune. Aucun branchement sur le 220 V.
```

Claude peut se tromper. Lis ses explications et vérifie les numéros de broches avant de brancher.

## ✅ Tester avant d'installer

1. Pose le capteur au-dessus d'un seau vide, puis remplis-le : la distance doit baisser.
2. Mouille le capteur de fuite avec un doigt humide : « Fuite d'eau » doit s'allumer.
3. Débranche le chargeur USB : « Courant » doit s'éteindre après 5 secondes.

## 📚 Sources

- ESPHome, capteur à ultrasons : https://esphome.io/components/sensor/ultrasonic/
- Home Assistant est-il gratuit ? : https://www.home-assistant.io/faq/is-it-free/
- Comment tourne Home Assistant : https://www.home-assistant.io/installation/how-home-assistant-runs/
- Pénurie d'eau à Lubumbashi, 6 octobre 2026 : https://www.mediacongo.net/article-actualite-168088_haut_katanga_les_habitants_de_lubumbashi_confrontes_a_des_penuries_d_eau_potable.html
- Exemples de prix de la carte : https://www.ebay.com/itm/ESP32-DevKitC-ESP32-WROOM-32D-ESP32-WROOM-32U-Core-Board-ESP32-Development-Board-/354645167721 et https://www.walmart.com/c/kp/esp-board

Les images de la vidéo (citerne, maison, carte, fuite) sont créées par IA pour illustrer.

**Abonne-toi à Avancées technologiques** pour la suite.
