# ⚡ PLAN : fais vérifier ton plan électrique par Claude

**Par Avancées technologiques (MARILTECH)** · Vérifié le 25 décembre 2026

Tu prends ton plan en photo, tu l'envoies à Claude, et il cherche les erreurs avant que l'électricien ne tire les câbles.

> ⚠️ **À lire d'abord.** Claude rend un **brouillon**. Il peut se tromper ou mal lire ta photo. Un **électricien qualifié** doit vérifier le plan, le corriger et le signer avant tous travaux. Ne touche jamais à une installation sous tension.

## 🧾 Mode d'emploi

1. Dessine ton plan sur papier ou prends celui de l'architecte. Écris les **dimensions**, le nom des pièces et l'emplacement des prises, des lampes et du tableau.
2. Prends une photo bien droite, avec une bonne lumière.
3. Ouvre [claude.ai](https://claude.ai) ou l'application Claude, puis ajoute la photo.
4. Colle le texte ci-dessous et remplis les crochets.
5. Réponds à ses questions, puis donne le résultat à ton électricien.

## 📋 Le texte à copier

```text
Voici la photo de mon plan de maison. Tu m'aides à préparer un BROUILLON de plan électrique, qui sera vérifié et signé par un électricien qualifié.

Mon pays : [RDC]. Surface : [95 m²]. Règles de référence : [NF C 15-100].
Appareils puissants prévus : [cuisinière, climatiseur, chauffe-eau, pompe...].

Étape 1. Dis-moi ce que tu lis sur le plan : pièces, dimensions, prises, lampes, tableau. Signale tout ce qui est illisible. Ne devine rien : pose-moi tes questions et attends mes réponses.

Étape 2. Cherche les erreurs. Pour chacune, donne : la pièce, le problème, la règle concernée, la correction, et la gravité (danger / à corriger / conseil).

Étape 3. Propose un brouillon corrigé, avec :
- un tableau pièce par pièce (prises, lampes, interrupteurs) ;
- un tableau des circuits (nombre de points, section du fil, disjoncteur, différentiel) ;
- un schéma simple du plan.

Étape 4. Relis ton propre travail contre la liste des règles, comme si tu cherchais à le refuser. Corrige ce que tu trouves.

Étape 5. Termine par la liste de ce que l'électricien doit mesurer ou calculer sur place : bilan de puissance, longueurs, terre, état du réseau.

Si tu n'es pas sûr d'une règle, dis-le clairement.
```

## ✅ Les règles à vérifier

Ces règles viennent de la **NF C 15-100**, la norme **française** des logements. C'est un bon repère, mais demande à ton électricien ce qui s'applique dans ton pays.

**Circuits**

1. Fil de **1,5 mm²** (disjoncteur 16 A) : **8 prises au maximum**.
2. Fil de **2,5 mm²** (disjoncteur 20 A) : **12 prises au maximum**.
3. Éclairage en 1,5 mm² : **8 points lumineux au maximum** par circuit.
4. Tous les circuits sont protégés par un différentiel **30 mA**, avec **2 au minimum** dans le logement.
5. **8 circuits au maximum** derrière chaque différentiel.

**Pièces**

6. Salon de moins de 28 m² : **5 prises au minimum**.
7. Salon de 28 m² et plus : **9 prises au minimum**, à adapter à l'usage.
8. Cuisine : **6 prises au minimum**, dont **4 au-dessus du plan de travail**, sur un circuit réservé en 2,5 mm².
9. Prises placées entre **5 cm** et **1,30 m** du sol.

**Salle de bains**

10. Aucune prise ordinaire à **moins de 60 cm** du bord de la douche ou de la baignoire. Pour une douche sans receveur, les distances changent : demande à l'électricien.

**Bon sens, surtout pendant les fêtes**

11. Jamais de rallonge branchée sur une autre rallonge.
12. Une prise, une rallonge ou un fil qui chauffe : coupe le courant au disjoncteur et fais contrôler.
13. Éteins les guirlandes avant de dormir ou de sortir.
14. Pas de fusible remplacé par un morceau de fil.

## 🔎 D'où vient l'histoire des 1 784 pièces ?

Solvaix a publié sur X une démonstration (novembre 2026) : Claude Opus 5.5 a placé l'installation complète d'une maison du Colorado, soit **1 784 pièces**, dont **19 circuits électriques**. Au premier passage, il y avait **26 collisions** entre éléments. Il les a toutes corrigées.

C'est une **simulation** publiée par son auteur, sur un plan fait pour ce test et avec des **codes américains**. Elle ne comprenait pas le calcul des charges. Nous ne l'avons pas refaite nous-mêmes.

## 📚 Sources

- [Démonstration de Solvaix sur X](https://x.com/Solvaix/status/2122759994672120184)
- [Legrand : la norme NF C 15-100 pour les prises](https://www.legrand.fr/questions-frequentes/quelle-est-la-norme-nf-c-15-100-pour-les-prises-de-courant)
- [Domomat : norme NF C 15-100](https://www.domomat.com/norme-nf-c-15-100)
- [123elec : norme des prises de courant](https://www.123elec.com/norme_prise_de_courant)
- [Engie : normes électriques de la salle de bains](https://particuliers.engie.fr/depannages-services/conseils-equipements-chauffage/conseils-sante-securite/respect-normes-electriques-salle-de-bains.html)
- [RTNC : incendies à Kinshasa, contrôle des raccordements demandé](https://rtnc.cd/recrudescence-des-incendies-a-kinshasa-le-president-tshisekedi-ordonne-une-serie-des-mesures-pour-renforcer-la-prevention-et-le-secours/)

---

🔔 Abonne-toi à **Avancées technologiques** pour la suite.
