# 🎬 VIDÉO — Créer une vidéo tech avec Mulango IA de A à Z

**Guide gratuit — Avancées technologiques — décembre 2026**

Tu as commenté **VIDÉO** sous notre épisode « Code Mode : Cloudflare, Anthropic et les MCP » ? Voici le processus réellement utilisé pour créer notre version.

> Important : il s'agit de notre méthode de production et de ses limites, pas d'une promesse de « génération illimitée ». Le personnage Mulango IA est un avatar 3D stylisé. La narration de cet épisode a été générée avec une voix masculine française de synthèse (**Hugo**), **pas un clonage de la voix personnelle du créateur**. La bouche de l'avatar n'a pas encore été synchronisée avec précision sur chaque syllabe.

## 1. Choisir un sujet et vérifier les sources

Sujet de notre vidéo : **« Le Code Mode rend-il les appels aux outils plus efficaces que le MCP traditionnel ? »**

Il faut distinguer :
- **MCP** : protocole pour exposer outils et ressources aux agents IA. Il n'est pas « mort ».
- **Code Mode** : une méthode où le modèle peut écrire du code pour orchestrer des appels d'API, souvent dans une sandbox, sans insérer dans le contexte la description exhaustive de tous les outils.
- **Programmatic Tool Calling** (Anthropic) : un mécanisme proche dans l'idée, permettant de piloter des outils par du code.

Le chiffre de **1,17 million de tokens** est un **exemple de calcul de Cloudflare** pour décrire son API complète ; ce n'est pas une consommation de chaque agent MCP. Les chiffres de **2 outils** et **~1 000 tokens** se rapportent à l'approche présentée dans l'article de Cloudflare.

Sources à lire :
- https://blog.cloudflare.com/code-mode/
- https://www.anthropic.com/engineering/advanced-tool-use
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling

## 2. Écrire un script court

Structure recommandée, pour environ 45–60 secondes :
1. **Accroche 0–4 s** : « Les MCP, comme tu les utilises aujourd'hui, c'est terminé ? »
2. **Problème 4–21 s** : trop de définitions d'outils / allers-retours possibles ; montrer la comparaison et préciser la portée des chiffres.
3. **Solution 21–35 s** : Code Mode, sandbox, script unique, Programmatic Tool Calling.
4. **Nuance 35–41 s** : « Les MCP ne disparaissent pas. »
5. **Question et appel à l'action 41–54 s** : « Commente VIDÉO pour recevoir ce guide. Abonne-toi à Avancées technologiques. »

Ne fais pas dire à la vidéo que tous les usages du protocole MCP sont obsolètes : c'est incorrect.

## 3. Créer son propre avatar

Utilise une photo de **toi** ou un portrait que tu as le droit d'exploiter. Crée un avatar 3D cohérent (visage, coiffure, barbe, vêtements) avec un générateur d'images.

Prépare :
- un portrait principal de face, buste et mains visibles ;
- plusieurs gestes : index levé, pointer sur le côté, paume ouverte ;
- un fond vert uniforme pour pouvoir intégrer le personnage au montage.

**La planche de poses n'est pas une vidéo parlante.** Pour parler et cligner des yeux naturellement, utilise un outil de *talking avatar* ou de *lipsync* avec un vrai fichier audio et vérifie le résultat.

Pour notre épisode, les mouvements ont été transférés depuis une référence de mouvement avec **Higgsfield Genjutsu**, puis incrustés. La synchronisation précise des lèvres n'a pas pu être finalisée dans ce rendu. Ne reproduis pas la vidéo d'un autre créateur sans disposer des droits sur la référence.

## 4. Générer une voix française

Notre épisode utilise **ElevenLabs** avec une voix de synthèse appelée **Hugo – Punchy French Creator**, puis une correction de niveau et un montage audio.

1. Écris le script final.
2. Choisis une voix française naturelle, énergique, prononçant correctement les termes techniques.
3. Génère le MP3, puis écoute-le en entier.
4. Utilise la parole enregistrée **comme horloge du montage**.
5. Transcris l'audio avec des **horodatages mot par mot**, pour faire apparaître les textes au bon moment.

Si tu veux **cloner ta propre voix**, il faut disposer des autorisations, du consentement et des fonctions de clonage de ton service. Cette vidéo n'a pas utilisé une voix personnelle clonée.

## 5. Créer de vraies animations liées au sujet

Pour le style « vert techno » de cette vidéo, le montage contient :
- grille et lumières vert néon animées ;
- carte « MCP classique » avec outils et appels ;
- compteur animé **1 170 000 tokens** avec barre de contexte ;
- terminal montrant un script exécutant plusieurs appels ;
- comparaison visuelle **2 outils vs 2 500+** ;
- cartes « Programmatic Tool Calling », « Les MCP ne disparaissent pas » ;
- CTA **« Commente VIDÉO »**.

Tu peux réaliser ces scènes avec un outil de montage, des images/animations personnalisées ou une combinaison d'images, de codes de dessin et de **FFmpeg**. Les interfaces sont **redessinées à titre illustratif**, pas des captures officielles.

## 6. Ajouter une musique utilisable légalement

Pour cet épisode, nous avons **synthétisé une courte musique électronique originale** : motifs simples, basse, percussions électroniques et effets de transitions. Ce n'est pas un extrait de chanson connue.

Mixage :
- monte l'énergie musicale, mais **baisse-la sous les phrases importantes** ;
- applique un limiteur léger pour éviter la saturation ;
- vérifie l'écoute sur le haut-parleur d'un téléphone ;
- ne récupère pas une chanson commerciale sans autorisation, surtout pour une vidéo destinée à la monétisation.

## 7. Assembler et exporter

Montage final :
1. Crée un projet **vertical 9:16**, par exemple **720 × 1280** ou **1080 × 1920**.
2. Place la narration sur la timeline.
3. Fais correspondre chaque animation au mot ou à la phrase prononcée.
4. Place Mulango IA sur les scènes pertinentes, avec des gestes visibles.
5. Ajoute des sous-titres lisibles et synchronisés.
6. Mixe musique et voix, ajoute les effets.
7. Exporte un **MP4 H.264 + AAC**, puis regarde la totalité du fichier avant publication.

Cet épisode dure **54 secondes**. Le processus réel a combiné **ElevenLabs**, **Higgsfield** et des scripts de composition **Python/Pillow + FFmpeg**. Ce n'est pas un pipeline totalement autonome réalisé par « AIOS ».

## 8. Déclencher le guide avec « VIDÉO » sur Facebook

Dans **Meta Business Suite → Messagerie → Automatisations → Réponse aux commentaires**, si l'option est disponible :
- Nom : **Guide VIDÉO - Mulango IA**
- Canal : **Messenger**
- Mot-clé : **VIDÉO** (tester aussi `VIDEO` si besoin)
- Réponse publique : « 📩 Ton guide de création vidéo est envoyé ! Vérifie tes messages privés et les demandes de messages. »
- DM : « Merci ! Voici le guide de création de notre vidéo de A à Z : [lien du présent fichier]. »

Teste depuis un compte qui n'administre pas la page avant de promettre l'envoi automatique. L'automatisation standard **ne prouve pas** que la personne suit ta Page. Invite-la à s'abonner, sans affirmer que le lien est bloqué aux non-abonnés.

---

**Avancées technologiques — Mulango IA**  
Ce guide est indépendant de Meta, Anthropic, Cloudflare, Higgsfield et ElevenLabs. Les marques citées appartiennent à leurs propriétaires.
