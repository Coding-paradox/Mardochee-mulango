# 📺 31 idées avec Claude Code — TV, ancien iPad, Wi-Fi et plus

**Tutoriel et vidéo originaux — Avancées technologiques / Mulango IA — décembre 2026**

Tu as commenté **31** sous la vidéo ? Bienvenue ! 🎬

La vidéo originale étudiée montre trois témoignages : une télévision transformée en panneau d'information, un ancien iPad utilisé pour la maison connectée, et un routeur diagnostiqué par Claude. **Nous n'avons pas validé ces témoignages** et ils ne démontrent pas que Claude Code peut directement modifier tous les appareils.

Ce guide propose **31 pistes de projets réalisables sous conditions**, pas 31 astuces garanties en un clic. Beaucoup nécessitent un ordinateur, un accès réseau autorisé, une API, ou un appareil compatible.

## 🎥 Tutoriel vidéo Mulango IA

**[▶️ Regarder le tutoriel vidéo Mulango IA (1 min 07 s)](https://d2ol7oe51mr4n9.cloudfront.net/user_3MYry4ZIZSeuqV3ZAnWfHGo4h8C/dd01fac6-2870-4c9a-ac02-7e6a1654b498.mp4)** — MP4 vertical avec voix française et animations originales.

📥 **[Télécharger le MP4 pour le regarder sur téléphone](https://d2ol7oe51mr4n9.cloudfront.net/user_3MYry4ZIZSeuqV3ZAnWfHGo4h8C/dd01fac6-2870-4c9a-ac02-7e6a1654b498.mp4)**

L'hébergement vidéo se fait sur un serveur média externe ; GitHub héberge ici le guide et les liens de distribution. La vidéo contient des schémas pédagogiques, pas des captures de manipulations effectivement réalisées sur une télévision ou un routeur.

Le tutoriel explique les trois scénarios sûrs ci-dessous. Il ne reproduit pas la vidéo originale d'un autre créateur.

## Préparation — installer Claude Code

1. Installer Claude Code selon la documentation : https://code.claude.com/docs/en/overview
2. Ouvrir **Visual Studio Code** et son terminal.
3. Créer un dossier de test, par exemple `D:\\Projets\\claude-maison-demo` sous Windows.
4. Lancer `claude` depuis ce dossier si Claude Code est installé.
5. Accorder uniquement les permissions nécessaires. Ne donne pas l'accès à un appareil qui ne t'appartient pas et ne désactive pas sa sécurité.

### Projet 1 — Vieille télévision → tableau de bord

**Principe :** un mini-PC ou ordinateur, relié en HDMI à une télévision, affiche une application web. **Il ne s'agit pas de pirater ou de reprogrammer le firmware de la télé.**

Matériel : TV équipée d'HDMI, ordinateur/mini-PC, navigateur web, réseau si les données sont en ligne.

Prompt à copier :
```text
Dans ce dossier de test, crée un tableau de bord web autonome
en HTML, CSS et JavaScript. Affiche l'heure, un agenda de démonstration,
une météo fictive clairement étiquetée et des ventes fictives.
Interface grande taille lisible à 3 mètres sur un écran TV 16:9.
N'utilise pas de données privées, de clés API ou de connexion externe.
Ajoute un README et des instructions de lancement en mode kiosque.
Ne touche pas au firmware ni aux paramètres de sécurité de la télévision.
```

Teste d'abord l'application sur l'ordinateur, puis ouvre-la sur l'écran HDMI. Pour la météo réelle, ajoute ensuite une API autorisée et sécurise ses clés.

### Projet 2 — Ancien iPad → tableau de bord domotique

**Principe :** une ancienne tablette peut afficher dans son navigateur compatible une interface d'une installation **Home Assistant** que tu administres. Cela ne réinstalle pas un ancien iOS et ne garantit pas les fonctionnalités sur toutes les versions.

Site officiel : https://www.home-assistant.io/

Prompt :
```text
Aide-moi à concevoir un tableau de bord Home Assistant pour ma maison.
Commence par une maquette avec lumières, capteurs et températures fictifs.
Privilégie les composants standards et l'affichage sur petit écran.
Explique les limitations des anciens navigateurs iPad.
N'accède à aucun appareil réel et ne modifie aucune automatisation
avant ma validation. Ne demande aucun mot de passe dans ce chat.
```

Ne publie pas ton Home Assistant sur Internet sans protection d'accès. Si l'iPad n'est pas compatible, utilise un autre écran au lieu de tenter de contourner les restrictions système.

### Projet 3 — Wi-Fi lent → diagnostic prudent

**Principe :** Claude peut **aider à interpréter des relevés et une configuration expurgée**, puis proposer des pistes. Il ne peut pas garantir un gain « x8 » et ne devrait pas changer un routeur sans sauvegarde et approbation.

Prompt :
```text
Tu es un assistant de diagnostic pour MON réseau domestique.
Je vais te fournir seulement des mesures de débit, la bande utilisée,
la puissance du signal et les paramètres non secrets du routeur.
Analyse les causes plausibles du débit lent : interférences radio,
distance, canal, congestion, câble, firmware, abonnement.
Propose une procédure de test réversible et graduelle.
Ne demande jamais le mot de passe Wi-Fi, la clé d'administration,
une sauvegarde complète contenant des secrets ou un accès distant.
Ne change rien automatiquement ; chaque modification doit être
approuvée par moi après sauvegarde.
```

Conseil : teste le débit par câble Ethernet et par Wi-Fi, au même moment, en relevant l'heure, l'appareil et la distance avant toute modification.

## 31 idées concrètes à explorer

### Télévision et écrans

1. Créer un tableau de bord HTML pour une télévision reliée à un mini-PC HDMI
2. Afficher un calendrier familial sur un écran secondaire via navigateur compatible
3. Construire un panneau météo avec une API autorisée et une clé conservée côté serveur
4. Créer un diaporama local pour une salle d'attente
5. Produire une page d'affichage des indicateurs d'un commerce
6. Créer un mode kiosque avec les paramètres autorisés du système du mini-PC

### Anciens appareils et maison connectée

7. Créer une page web légère consultable sur un ancien iPad compatible
8. Concevoir un tableau de bord Home Assistant pour visualiser les capteurs
9. Préparer des raccourcis de contrôle d'éclairage autorisés dans Home Assistant
10. Mettre en page un écran d'état de température et d'humidité
11. Construire une page locale qui récapitule l'état de plusieurs appareils
12. Créer une interface accessible en gros caractères pour une tablette ancienne

### Wi-Fi et réseau personnel

13. Établir une liste de contrôle pour diagnostiquer une connexion lente
14. Analyser un relevé de puissance du signal Wi-Fi sans mots de passe
15. Comparer les canaux radio après un scan réalisé avec un outil autorisé
16. Mettre en forme un tableau de tests de débit faits à plusieurs endroits
17. Expliquer une configuration de routeur anonymisée avant toute modification
18. Créer une checklist de sauvegarde et restauration de la configuration
19. Établir une carte simple de couverture réseau à partir de mesures

### Ordinateur et productivité

20. Créer un script local qui classe des fichiers de démonstration par extension
21. Créer un tableau de bord d'utilisation disque à partir de données locales autorisées
22. Produire une sauvegarde de projet de code vers un dossier de test
23. Créer une page de suivi des dépenses fictives
24. Écrire une application de listes de tâches utilisable dans un navigateur
25. Créer un générateur de rapport PDF à partir de données non sensibles

### Automatisation et développement

26. Écrire des tests automatisés pour un tableau de bord web
27. Analyser des journaux techniques anonymisés pour repérer des erreurs
28. Créer une API locale de démonstration pour des capteurs simulés
29. Mettre en place des notifications sur un événement de test
30. Rédiger une documentation d'installation pour un petit projet
31. Créer un simulateur de réseau domestique sans toucher aux appareils réels

## Ce que Claude Code ne fait pas automatiquement

- Il n'a pas un accès universel à toutes les télévisions, tablettes ou routeurs.
- Les appareils peuvent exiger des **SDK, API, firmwares ou protocoles officiels**.
- Sans accès autorisé, il ne peut pas modifier l'appareil.
- Un projet « créé » ne signifie pas qu'il est installé, sécurisé ou fonctionnel.
- Les performances observées chez un autre créateur ne sont pas des garanties.

## Conseils de sécurité

- Ne travaille que sur des appareils et réseaux **que tu possèdes ou es explicitement autorisé à administrer**.
- Sauvegarde avant toute modification ; utilise des configurations de test.
- Ne partage ni mots de passe, ni clés API, ni informations personnelles.
- Garde une confirmation humaine pour les changements réseau ou domotiques.
- Vérifie les licences et les droits avant de republier une vidéo tierce.

## Ressources

- Claude Code : https://code.claude.com/docs/en/overview
- Claude Code permissions et checkpoints : https://code.claude.com/docs/en/how-claude-code-works
- Home Assistant : https://www.home-assistant.io/
- GitHub Releases pour distribuer les fichiers MP4 volumineux : https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases

---

**Mulango IA — Avancées technologiques**

La publication « 31 » est une ressource éducative autonome. Les démonstrations doivent être vérifiées sur le matériel de chaque utilisateur.
