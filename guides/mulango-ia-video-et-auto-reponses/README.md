# 🎬 Créer un avatar IA qui parle et présente des actualités technologiques

**Guide pratique — Avancées technologiques · Édition du 30 novembre 2026**

> Réalisé pour les personnes qui veulent produire une vidéo verticale avec un présentateur animé, une voix off française, des gestes et un appel à l'action. Exemple fil rouge : « Claude peut-il désormais corriger ton code à ta place ? ».

**Objectif :** partir de sa propre photo, créer un personnage cohérent, l'animer avec synchronisation labiale, produire des scènes explicatives et exporter un MP4 prêt pour Facebook.

⚠️ **À savoir :** la vidéo animée demande généralement des crédits ou un abonnement selon l'outil. Une pose générée n'est **pas** une vraie animation labiale. Ne prétendez pas que le rendu est final avant de l'avoir visionné, ni que Meta peut vérifier automatiquement l'abonnement à une Page.

## 1. Matériel nécessaire

- Une photo nette, de face ou trois quarts, autorisée par la personne représentée (pour votre propre visage, vous êtes le sujet).
- Un script en français de 100 à 160 mots pour environ 45 à 75 secondes (la durée varie selon la voix).
- Une connexion et des comptes pour la génération d'avatar et la synthèse vocale.
- Un logiciel de montage tel que CapCut, DaVinci Resolve, Descript ou FFmpeg.
- Une Page Facebook gérée dans Meta Business Suite, si vous souhaitez automatiser des messages.

### Outils qui ont servi ou peuvent servir

| Étape | Outil possible | Fonction |
|---|---|---|
| Avatar cohérent | Générateur d'image (ou création graphique) | Illustration 3D inspirée de votre propre photo |
| Voix française | ElevenLabs ou voix HeyGen | Narration et fichier MP3 |
| Personnage réellement parlant | HeyGen Talking Photo / Avatar 6 | Synchronisation des lèvres, micro-expressions et gestes guidés |
| Clips supplémentaires | Higgsfield / Runway | B-roll et séquences animées |
| Montage | CapCut / Descript / FFmpeg | Démonstrations, titres, calques et son |
| Diffusion | Meta Business Suite | Publication et automatisations disponibles dans votre compte |

Ces produits ont des offres et des limites qui changent : vérifiez les prix et quotas affichés **avant** toute génération.

## 2. Fabriquer le personnage à partir de votre photo

1. Utilisez **votre propre photo** ou obtenez l'accord de la personne.
2. Demandez une illustration **3D stylisée**, en conservant les traits importants du visage, la coiffure, la barbe, la tenue et les accessoires.
3. Préparez une **planche de six gestes** : index levé, doigt pointé latéralement, paume ouverte, pouce levé, bras croisés, doigt vers le bas.
4. Placez chaque personnage sur un fond **vert pur #00FF00** ou demandez une image à fond transparent si l'outil la prend en charge.
5. Comparez minutieusement les six portraits : le personnage doit rester le même. Corrigez les incohérences avant la vidéo.

**Exemple de demande à un générateur d'images :**

```text
Crée un personnage de présentateur 3D stylisé inspiré de ma photo fournie.
Conserve ses traits du visage, sa coiffure, sa barbe, ses vêtements
et ses accessoires. Expression sympathique, cadrage taille ou mi-corps,
mains bien visibles. Fond vert pur #00FF00.
Fournis six poses cohérentes : index levé, doigt pointant le texte,
main ouverte, pouce levé, bras croisés, index vers le bas.
Aucun texte et aucune autre personne dans l'image.
```

**Attention :** une planche de poses ne suffit pas à faire bouger naturellement les lèvres et les paupières. Ne dessinez pas une nouvelle bouche par-dessus une photo fixe : cela crée facilement des déformations.

## 3. Vérifier le sujet et rédiger la narration

Pour une actualité récente, cherchez d'abord l'annonce officielle, sa **date exacte**, les fonctionnalités annoncées et les limites connues. Évitez de présenter une possibilité future comme un outil déjà ouvert à tout le monde.

Structure simple de la narration :

- **0–5 s — accroche :** « Et si ton assistant IA pouvait relire une pull request ? »
- **5–15 s — contexte :** annoncer le produit, l'éditeur et la date.
- **15–40 s — démonstration :** montrer une revue de code, une correction et les tests.
- **40–50 s — nuance :** l'IA peut se tromper et la revue humaine reste importante.
- **Fin — question + signature :** « Et toi, tu lui confierais ton code ? Abonnez-vous à Avancées technologiques ! »

Avant la synthèse, lisez le script à voix haute ; corrigez les formulations artificielles et explicitez les mots anglais difficiles.

## 4. Créer la voix off masculine française

1. Ouvrez ElevenLabs, HeyGen ou une solution TTS française de votre choix.
2. Sélectionnez une voix dont la **langue et l'accent sont français** (écoutez la prévisualisation).
3. Générez **une seule prise** du texte final.
4. Écoutez le MP3, vérifiez la prononciation des marques, le débit et la présence du message de conclusion.
5. Conservez le même fichier et la même voix durant le montage. Utilisez du son que vous êtes autorisé à employer.

Une voix peut sembler française dans son descriptif mais mal prononcer du code : testez la qualité **à l'oreille** avant la vidéo.

## 5. Donner vie à l'avatar : paroles, yeux, gestes

Utilisez un **moteur de Talking Photo / Avatar Video** comme HeyGen, avec :
- l'**image unique** du personnage, visage net, le buste et les mains autant que possible visibles ;
- le **fichier audio français déjà généré** (évite une seconde synthèse différente) ;
- un format **vertical 9:16** ;
- un prompt de mouvement adapté.

**Prompt de mouvement de départ :**

```text
Présentateur 3D sympathique, debout face caméra.
Synchronisation naturelle des lèvres avec la voix française.
Clignements des yeux discrets et crédibles, petites rotations de tête.
Pendant les explications : index levé, bras pointant les informations
à droite du cadre, paume ouverte, gestes de présentation fluides.
Conserver exactement le même visage, la tenue et les accessoires.
Éviter les grimaces, doigts supplémentaires et mouvements brusques.
```

**Important :** le moteur peut produire des gestes naturels **sans garantir** que l'index désignera le mot exact au moment exact. Pour cela, synchronisez les scènes au montage et positionnez les mots là où il pointe. Une prévisualisation de 5 à 10 secondes permet d'éviter de gaspiller les crédits d'un long rendu.

## 6. Monter un épisode professionnel

- **A-roll :** l'avatar qui parle, debout et visible, sur un fond neutre ou vert facilement supprimé.
- **B-roll :** captures d'interface, blocs de code, illustrations de technologies, dates et graphiques.
- **Sous-titres :** contrastés, courts, lisibles sur téléphone. Vérifiez les accents.
- **Hiérarchie visuelle :** gardez l'avatar au premier plan ou dans un tiers de l'écran et laissez le reste pour les démonstrations.
- **Signature constante :** « Avancées technologiques », même typographie, même palette, même voix retenue.
- **Exports :** MP4, H.264, 1080×1920 (si disponible), 9:16, audio AAC. Regardez le MP4 complet **avant** de publier.

### Checklist qualité avant Facebook

- [ ] Le visage et les vêtements restent cohérents.
- [ ] Les lèvres bougent **au bon endroit** et semblent suivre les syllabes.
- [ ] Les yeux clignent sans être déformés.
- [ ] Les mains n'ont pas de doigts anormaux.
- [ ] Les mots pointés à l'écran sont bien ceux expliqués.
- [ ] La voix est claire, naturelle et suffisamment forte.
- [ ] Les faits annoncés ont été vérifiés.
- [ ] « Abonnez-vous à Avancées technologiques ! » est audible en fin de vidéo.
- [ ] Le MP4 fonctionne sur un téléphone.

## 7. Partager le guide en automatique sur Facebook

Consultez **[le guide d'automatisation Meta Business Suite](./META-BUSINESS-SUITE.md)** pour les messages prêts à copier, les variantes de configuration et les limites de la vérification d'abonnement.

**Mot-clé conseillé :** `CLIENT` ou `GUIDE` (choisissez-en un pour votre publication).

> ⚠️ **Suivre la Page :** les automatisations ordinaires de commentaires ne fournissent pas une vérification universelle et fiable du statut d'abonné de chaque auteur. Ne promettez pas « le guide sera refusé aux non-abonnés » sans un contrôle que vous avez réellement testé. Un dépôt GitHub **public** est en outre consultable par tout internaute disposant du lien.

## 8. Ressources documentaires

- [Meta : automatisations de la messagerie Business Suite](https://fr-fr.facebook.com/business/learn/lessons/meta-business-suite-inbox-insights)
- [Meta Graph API — commentaires](https://developers.facebook.com/docs/graph-api/reference/comment)
- [Meta — Webhooks de Pages](https://developers.facebook.com/docs/graph-api/webhooks/getting-started/webhooks-for-pages)
- [GitHub — créer un dépôt](https://docs.github.com/fr/repositories/creating-and-managing-repositories/creating-a-new-repository)

---

**Auteur : Avancées technologiques — Mulango IA.**
Ce guide est un tutoriel indépendant ; il n'est pas affilié à Meta, GitHub, HeyGen, ElevenLabs, Anthropic ou OpenAI. Les logos et noms cités restent ceux de leurs titulaires.
