# NÉON — Donner un rendu réaliste à un jeu 3D avec l'IA

**Mulango IA · Avancées technologiques** | 28 décembre 2026

Tu as demandé à une IA de créer un jeu de voiture en 3D. Le jeu fonctionne, mais ressemble encore à une maquette : bâtiments répétitifs, route plate, éclairage sans relief. Comment passer à une rue nocturne crédible, avec des néons, la pluie et des reflets, **sans casser le jeu** ?

Voici les six techniques présentées dans le Reel NÉON, comment les mettre en œuvre et les prompts à utiliser avec Claude Code (ou un autre assistant de programmation).

> Le Reel illustre une transformation graphique. Il ne fournit pas le code source du jeu original ni son moteur. Ce guide propose une mise en œuvre indépendante avec Three.js et TypeScript pour un jeu web. Les valeurs proposées sont des points de départ, pas des réglages universels ni une garantie de photoréalisme.

## Sommaire

- [Préparer un prototype](#préparer-un-prototype)
- [Les six techniques](#les-six-techniques)
- [Le prompt complet](#le-prompt-complet)
- [Vérifier les performances](#vérifier-les-performances)
- [Ressources utiles](#ressources-utiles)

## Préparer un prototype

Prérequis pour la voie web : PC Windows, macOS ou Linux, un navigateur compatible WebGL 2, Node.js LTS compatible avec Vite, et un éditeur comme VS Code. L'assistant IA est facultatif : tu peux aussi coder les changements à la main. Three.js et Vite sont disponibles gratuitement ; un abonnement à un assistant IA ou certains modèles 3D peuvent coûter de l'argent.

**Tu as déjà un jeu ?** Ne recrée pas ton projet. Fais une sauvegarde, ouvre son dossier dans Claude Code, puis demande-lui d'identifier le moteur, le fichier de scène, les contrôles, les collisions et la boucle de rendu. Travaille dans une branche ou une copie dédiée. Si tu utilises Godot, Unity ou Unreal, conserve ce moteur et transpose les concepts ; les extraits TypeScript de ce guide concernent Three.js.

**Tu débutes ?** Dans PowerShell ou un terminal :

```bash
node -v
npm -v
npm create vite@latest neon-3d -- --template vanilla-ts
cd neon-3d
npm install
npm install three
npm install -D @types/three
npm run dev
```

Ouvre l'adresse locale affichée par Vite. Commence par une petite rue droite, un sol, quelques immeubles, un véhicule simple et une caméra à la troisième personne. Pas besoin d'une base de données, de compte cloud ni d'une carte entière pour ce prototype.

Dans Claude Code, depuis ce dossier, utilise ce premier prompt :

```text
Crée un prototype de jeu de conduite dans le navigateur avec Three.js + TypeScript.
Utilise WebGLRenderer et un projet Vite existant. Une seule rue jouable :
route, trottoirs, bâtiments simples, voiture provisoire, caméra suiveuse.
Contrôles WASD/flèches, accélération et freinage progressifs, collisions simples
avec les limites de la rue, déplacement indépendant du taux d'images.
Prévois une interface de réglage des effets OFF/ON et la remise à zéro de la scène.
N'utilise pas de ressources externes payantes ni d'API. Génère des objets
primitifs pour le prototype, puis indique où placer les modèles GLB et textures.
Ne commence pas les effets avancés avant que le prototype fonctionne.
Lance npm run build et dis-moi quels tests restent à effectuer dans le navigateur.
```

Teste les commandes, le freinage, la caméra, la taille de la rue et les collisions. Fais une capture avant les changements, avec une position de caméra reproductible.

## Les six techniques

| Technique | Ce qu'elle apporte | Coût à surveiller |
| --- | --- | --- |
| 1. Instancing | Davantage d'objets répétitifs dans la scène | Nombre d'objets et zones visibles |
| 2. Textures PBR | Matières crédibles, relief visuel et rugosité | Mémoire GPU, résolution des textures |
| 3. Reflets | Carrosserie brillante et chaussée humide | Rendus supplémentaires de la scène |
| 4. Bloom | Halos sur les néons et les phares | Résolution du post-traitement |
| 5. Lumière volumétrique | Faisceaux visibles dans la brume | Transparences, surcoût GPU |
| 6. Étalonnage | Ambiance cinématographique cohérente | Lisibilité, exposition, contraste |

### 1 — Instancing : construire une ville sans multiplier les appels de rendu

Ne crée pas 500 objets identiques séparément si leurs formes et matières sont communes. Les instances partagent les ressources et stockent surtout leurs transformations (position, rotation, échelle). On obtient une rue plus riche sans multiplier inutilement les appels de dessin.

Exemple : regrouper des modules de façades similaires dans une instance. Cet extrait suppose que `THREE` est importé et que la variable `scene` est déjà créée.

```ts
const count = 60;
const geo = new THREE.BoxGeometry(5, 10, 5);
const mat = new THREE.MeshStandardMaterial({ color: 0x727d89 });
const buildings = new THREE.InstancedMesh(geo, mat, count);
const dummy = new THREE.Object3D();

for (let i = 0; i < count; i++) {
  const side = i % 2 === 0 ? -1 : 1;
  const height = 0.8 + (i % 5) * 0.22;
  dummy.position.set(side * 10, 5 * height, -Math.floor(i / 2) * 7);
  dummy.scale.set(1, height, 1);
  dummy.updateMatrix();
  buildings.setMatrixAt(i, dummy.matrix);
}
buildings.instanceMatrix.needsUpdate = true;
buildings.computeBoundingSphere();
scene.add(buildings);
```

Pour éviter une ville monotone, crée quelques familles de modules et des variantes de couleur, de hauteur et d'orientation. Pour une grande carte, divise les instances en blocs spatiaux : un bloc éloigné peut alors être masqué. La géométrie de collision n'est pas générée automatiquement par l'instancing.

**Prompt 1 :**

```text
Optimise les objets répétitifs de ma rue (fenêtres, façades, lampadaires,
arbres, mobilier) avec InstancedMesh ou l'équivalent de mon moteur.
Regroupe par géométrie/matériau et par zone. Ajoute des variantes de hauteur,
couleur et orientation déterministes. Préserve la collision et le gameplay.
Compare les draw calls, triangles et FPS avant/après à caméra identique.
```

[Documentation Three.js : InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html)

### 2 — Textures PBR : donner une vraie matière à l'asphalte, au métal et aux murs

PBR signifie *Physically Based Rendering*. Une surface réagit à la lumière selon ses propriétés ; ne la traite pas comme une simple image collée sur un cube.

Un ensemble de textures PBR contient souvent :

- **Base color / albedo** : couleur de la matière, sans éclairage peint.
- **Normal** : variation de la direction des surfaces pour simuler le relief et les petites rayures sans ajouter de géométrie.
- **Roughness** : rugosité ; faible = reflets plus nets, forte = reflets diffus.
- **Metalness** : comportement métallique ; asphalte, pierre et caoutchouc sont non métalliques.
- **AO** (ambient occlusion) : assombrissement local de certaines cavités. Ce n'est pas une vraie ombre dynamique.

Télécharge un matériau d'asphalte, pierre ou métal depuis [Poly Haven](https://polyhaven.com/textures) ou [ambientCG](https://ambientcg.com/). Commence avec 1K, puis monte à 2K uniquement pour les surfaces proches si nécessaire. Place les fichiers dans `public/textures/`, en conservant un registre de leurs licences.

Exemple : adapte les noms aux fichiers réellement téléchargés.

```ts
const loader = new THREE.TextureLoader();
const baseColor = loader.load('/textures/asphalt-color.jpg');
baseColor.colorSpace = THREE.SRGBColorSpace;
const normal = loader.load('/textures/asphalt-normal.jpg');
const roughness = loader.load('/textures/asphalt-roughness.jpg');

for (const texture of [baseColor, normal, roughness]) {
  texture.wrapS = texture.wrapT = THREE.RepeatWrapping;
  texture.repeat.set(4, 20);
}

const asphalt = new THREE.MeshStandardMaterial({
  map: baseColor,
  normalMap: normal,
  roughnessMap: roughness,
  roughness: 0.8,
  metalness: 0,
});
```

Les cartes de données (normales, rugosité, métal) restent sans conversion sRGB. Les textures de couleur sont marquées sRGB. Vérifie les canaux et la convention de normales fournie ; évite de mélanger aveuglément des fichiers DirectX et OpenGL.

**Prompt 2 :**

```text
Attribue des matériaux PBR cohérents à ma scène : chaussée, trottoirs,
façades, pneus et carrosserie. Utilise les textures locales disponibles
et les bons espaces colorimétriques. Ne télécharge rien sans me montrer
la source et la licence. Corrige les UV répétitives, choisis la résolution
selon la distance et recycle les matériaux. Garde une variante sans textures.
```

[MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html) · [MeshPhysicalMaterial](https://threejs.org/docs/pages/MeshPhysicalMaterial.html)

### 3 — Reflets : une route mouillée, pas un miroir partout

Une chaussée mouillée renvoie davantage les lumières et la carrosserie reflète son environnement. La rugosité seule ne crée pas les reflets des objets animés de la scène.

- Commence par un environnement HDRI adapté à la nuit (éclairage et reflets d'ambiance). Three.js utilise `scene.environment` ; les cartes d'environnement sont filtrées pour les matériaux PBR.
- Sur la peinture de voiture, teste `MeshPhysicalMaterial` avec `clearcoat: 0.8`, `clearcoatRoughness: 0.2` et ajuste la rugosité. Le vernis représente une couche brillante au-dessus de la peinture.
- Pour une flaque plane dynamique, l'addon `Reflector` propose une caméra de réflexion. Il est compatible avec `WebGLRenderer`. Il coûte un rendu supplémentaire : commence par une petite zone et une cible 256–512 px. Ne superpose pas deux surfaces coplanaires.
- Sur la route, mélange les zones sèches et humides avec une carte de rugosité. Pour une version avancée, le reflet de la flaque doit être atténué et déformé selon cette rugosité ; ne présente pas un miroir parfait comme un asphalte réaliste.

**Prompt 3 :**

```text
Ajoute un éclairage d'environnement nocturne HDRI local et des reflets
plausibles sur la carrosserie et la chaussée humide.
Commence par le PBR et une seule flaque plane Reflector à résolution réduite.
Fais varier la rugosité de l'asphalte, évite le z-fighting et respecte
les couleurs de la scène. Ajoute un interrupteur Reflets et une option
basse qualité sans rendu supplémentaire. Mesure le coût en FPS.
```

[Reflector](https://threejs.org/docs/pages/Reflector.html) · [HDRI Poly Haven](https://polyhaven.com/hdris)

### 4 — Bloom : donner de l'éclat aux néons et aux phares

Le bloom crée un halo autour des zones lumineuses. Il ne remplace pas l'éclairage : les enseignes doivent avoir des matériaux émissifs, et des lumières séparées peuvent illuminer les surfaces proches.

Exemple de chaîne de post-traitement avec Three.js. Extrait à intégrer après la création de `renderer`, `scene` et `camera`.

```ts
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
const bloom = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  0.6, // intensité
  0.35, // rayon
  0.9, // seuil de luminance
);
composer.addPass(bloom);
composer.addPass(new OutputPass());

const neon = new THREE.MeshStandardMaterial({
  color: 0x180c33,
  emissive: 0x42baff,
  emissiveIntensity: 3,
});
```

Associe ce matériau à une enseigne. Dans la boucle existante, appelle `composer.render(deltaSeconds)` à la place de `renderer.render(scene, camera)` (ne lance pas une deuxième boucle). Redimensionne caméra, renderer et composer lorsque la fenêtre change. L'OutputPass effectue la conversion de sortie et le tone mapping : évite de les appliquer deux fois.

Diminue l'intensité si l'image devient floue ou les panneaux illisibles. Ajuste en fonction des valeurs lumineuses de la scène. Pour les appareils modestes, désactive le bloom ou réduis la résolution.

**Prompt 4 :**

```text
Crée des enseignes néon bleues et ambre, des phares et des feux arrière
avec matériaux émissifs. Ajoute UnrealBloomPass dans la chaîne de rendu :
RenderPass -> Bloom -> OutputPass. Les halos restent subtils, sans brûler
les blancs ni masquer les obstacles. Fais rebondir visuellement la lumière
sur les surfaces via des sources locales limitées. Prévois ON/OFF et resize.
```

[UnrealBloomPass](https://threejs.org/docs/pages/UnrealBloomPass.html) · [Post-processing](https://threejs.org/manual/pages/post-processing.html)

### 5 — Lumière volumétrique : donner une atmosphère à la pluie et à la brume

Dans une scène réelle, les particules suspendues dans l'air diffusent la lumière. Cela rend les faisceaux de phares et de lampadaires visibles.

Commence par une approximation peu coûteuse sur le web :

```ts
scene.fog = new THREE.FogExp2(0x10192b, 0.018);
```

Adapte la densité à l'échelle de ta scène et harmonise le fond. **FogExp2 est un brouillard de distance, pas un vrai éclairage volumétrique**. Complète-le par quelques cônes de lumière avec un matériau transparent dégradé (par exemple un shader d'atténuation), des spots et un petit système de particules de pluie. Les cônes doivent s'atténuer vers leurs bords, respecter l'occlusion et ne pas masquer la route ; limite la transparence superposée. Un véritable volume illuminé nécessite une technique plus avancée (par exemple ray marching ou la fonctionnalité volumétrique du moteur).

**Prompt 5 :**

```text
Ajoute une ambiance de nuit humide : brume discrète et pluie légère.
Implémente d'abord FogExp2, puis des faisceaux de phares/lampadaires
approximés par des cônes transparents à gradient, avec peu de particules
et aucun obstacle masqué. Indique clairement si l'effet est simulé.
N'ajoute un vrai rendu volumétrique que si le moteur et le budget GPU le permettent.
Ajoute un réglage de densité et un profil mobile sans les cônes ni la pluie.
```

[FogExp2](https://threejs.org/docs/pages/FogExp2.html) · [Brouillard Three.js](https://threejs.org/manual/pages/fog.html)

### 6 — Étalonnage : rendre les couleurs cohérentes

C'est le dernier réglage de l'image : contraste, exposition, couleur des ombres et des hautes lumières. Il donne une identité visuelle à la rue, mais ne corrige pas une mauvaise scène 3D.

- Définis une direction artistique : nuit bleue et lumières chaudes, asphalte sombre, néons colorés.
- Garde un tone mapping adapté (ex. ACES Filmic) et une exposition progressive. Ne noircis pas les détails essentiels à la conduite.
- Si tu utilises une LUT ou un shader de grading, respecte l'espace colorimétrique d'entrée attendu par ce traitement et la conversion de sortie ; teste sans LUT d'abord.
- Maintiens les textes de l'interface et les indications du jeu lisibles. Un rendu réaliste n'est pas forcément un bon jeu.

**Prompt 6 :**

```text
Harmonise l'étalonnage de la scène en choisissant une palette nuit bleue,
enseignes chaudes et reflets ambrés. Utilise une exposition ajustable,
un tone mapping filmique et une conversion sRGB correcte.
Conserve les détails des ombres, les blancs maîtrisés et la lisibilité des feux.
Crée deux préréglages : naturel et cinématique. Ne modifie pas le gameplay.
```

[OutputPass](https://threejs.org/docs/pages/OutputPass.html)

## Le prompt complet

Si tu disposes déjà d'un jeu, copie ce prompt dans Claude Code après l'ouverture du dossier. Il reprend les six demandes dans l'ordre, mais impose de valider chaque étape.

```text
Tu es développeur senior en rendu 3D temps réel et optimisation de jeux.

OBJECTIF
Transforme visuellement mon jeu de conduite existant en une rue nocturne
réaliste : carrosserie, chaussée mouillée, façades, néons, pluie et reflets.
Préserve la conduite, les collisions, les contrôles, les véhicules existants
et toutes les fonctionnalités de mon jeu. Ne change pas de moteur.

AVANT DE MODIFIER
1. Inspecte le projet : moteur, dépendances, boucle de rendu, caméra et assets.
2. Fais un état initial (capture à caméra identique et métriques).
3. Propose les fichiers à modifier. Travaille dans une branche ou une copie.
4. Réutilise mes ressources. Aucun asset payant ou sans licence claire.

EN SIX LOTS
1. Instancing : regroupe les éléments répétitifs, varie les modules, gère
   les zones visibles et préserve les collisions.
2. PBR : matières d'asphalte, pierre, métal, pneus et peinture de voiture.
   Cartes albedo, normal et roughness, échelles UV et colorimétrie correctes.
3. Reflets : éclairage HDRI local, vernis de carrosserie et flaques limitées.
   Privilégie une solution adaptée au matériel cible.
4. Bloom : halos contrôlés uniquement autour des éléments lumineux.
5. Atmosphère : brume légère, pluie et approximation de faisceaux volumétriques
   si le moteur ne propose pas de véritable éclairage volumétrique.
6. Étalonnage : exposition, contraste, palette nocturne et tone mapping,
   avec une interface lisible en permanence.

CONTRAINTES
- Un interrupteur ON/OFF pour chaque effet et des profils faible/moyen/élevé.
- Les réglages doivent être centralisés, réversibles et documentés.
- Une seule boucle de rendu ; réutilise les ressources et libère la mémoire.
- Ne change pas de dépendance majeure, d'architecture ou de logique de jeu
  sans expliquer la raison et obtenir mon accord.
- Aucun secret, donnée privée ou service payant dans le code.

VALIDATION
Après chaque lot, lance les tests existants et la compilation. Fais une
capture avant/après au même point, vérifie la conduite et les collisions,
note les FPS, le temps par image et les draw calls. Si le rendu manque de
fluidité, réduis les effets les plus coûteux avant d'ajouter le lot suivant.
Arrête-toi à la fin de chaque lot pour que je valide le résultat.
```

## Vérifier les performances

Un jeu à 60 FPS dispose d'environ 16,7 ms par image ; à 30 FPS, 33,3 ms. Ce sont des budgets cibles, pas une garantie. Mesure sur **l'appareil cible réel**, pas uniquement sur un PC puissant.

| Profil | Suggestions de départ |
| --- | --- |
| Faible | Pixel ratio max 1, textures 1K ou moins, reflets HDRI uniquement, pas de volumétrique, bloom OFF |
| Moyen | Pixel ratio max 1,5, textures 1K/2K selon la distance, bloom léger, une flaque 256 px |
| Élevé | Pixel ratio max 2, textures détaillées adaptées à la scène, reflets sélectifs, atmosphère enrichie |

Adapte les réglages au matériel. Un écran haute densité peut rendre plusieurs fois plus de pixels ; limiter le pixel ratio peut améliorer énormément la fluidité.

**Recette de validation** : même caméra, même véhicule, même parcours et conditions de test (résolution et profil). Après le chargement, mesure une période stable d'au moins 30 secondes. Note FPS moyen, temps par image (notamment les pics), appels de dessin (voir `renderer.info.render.calls`), mémoire/ressources et stabilité. Avec plusieurs passes, configure `renderer.info.autoReset = false` et réinitialise les compteurs une fois par image pour obtenir des chiffres comparables. Ne compare pas des mesures provenant de deux appareils différents.

| Test | Résultat à obtenir |
| --- | --- |
| Conduite et collisions | Identiques avant/après les effets |
| Instancing | Appels de dessin réduits à contenu comparable |
| PBR | Pas de texture manquante, UV et couleurs correctes |
| Reflets | Pas de scintillement, de route transformée en miroir |
| Bloom | Enseignes lumineuses, détails et HUD lisibles |
| Brume | Obstacles visibles, pas de chute excessive des FPS |
| Étalonnage | Pas de noirs bouchés ni de blancs brûlés |
| Redimensionnement et mobile | Jeu et réglages restent utilisables |
| Build | `npm run build` se termine sans erreur ; tester aussi `npm run preview` |

Pour publier un jeu web Vite, le build statique est généré dans `dist/`. Ce dossier peut être hébergé sur un service statique (GitHub Pages, par exemple), avec le chemin de base Vite correctement configuré si le site est sous un sous-répertoire. Vérifie le chargement des fichiers et les licences avant de publier. Aucun déploiement de jeu n'est nécessaire pour utiliser le présent guide.

## Ressources utiles

| Ressource | Utilité |
| --- | --- |
| [Three.js](https://threejs.org/) | Moteur graphique 3D JavaScript |
| [Exemples Three.js](https://threejs.org/examples/) | Références de rendu et de post-traitement |
| [Vite](https://vite.dev/guide/) | Création et compilation du projet TypeScript |
| [Claude Code](https://code.claude.com/docs/) | Assistant pour travailler dans un projet existant |
| [Poly Haven](https://polyhaven.com/) | HDRI, textures et modèles CC0 ([licence](https://polyhaven.com/license)) |
| [ambientCG](https://ambientcg.com/) | Matériaux PBR et assets CC0 |
| [Blender](https://www.blender.org/) | Modélisation, création et export GLB/glTF |

Les extraits sont des exemples d'intégration, pas un jeu complet testé sur tous les appareils. Vérifie les API de la version installée (`npm ls three vite`), conserve le fichier de verrouillage des dépendances et adapte les noms de fichiers aux ressources réellement présentes.

**À retenir :** le réalisme est le résultat d'une scène bien construite, de matières cohérentes, d'un éclairage maîtrisé et d'une bonne optimisation. L'IA peut aider à implémenter ces techniques, mais c'est le test dans le moteur qui valide le résultat.

---

**Merci d'avoir commenté NÉON !** 🔥

Abonne-toi à **Avancées technologiques** pour d'autres astuces et guides pratiques.

*Mulango IA*
