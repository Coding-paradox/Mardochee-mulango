# Claude Cowork — Enregistrer sa première compétence
**Guide gratuit en français — Mulango IA | Avancées technologiques**  
Mot-clé : COMPETENCE. Documentation vérifiée le 10 décembre 2026.

## Pourquoi enregistrer une compétence ?
Une compétence (Skill) est une procédure réutilisable. Montrez à Claude comment réaliser une opération, expliquez vos décisions et examinez les instructions qu'il propose. Ce n'est ni un entraînement du modèle ni une garantie d'exécution parfaite.

## 1. Prérequis
Pour la fonction d'enregistrement : Claude Desktop sur Mac, dans Cowork, avec un forfait Pro, Max, Ultra ou Team. L'enregistrement n'est pas proposé dans le chat classique, sur Windows, ni avec Free ou Enterprise selon la documentation actuelle. Les compétences personnalisées classiques restent une autre possibilité, notamment sur Windows, lorsque les fonctions requises sont activées.
Téléchargement officiel : https://claude.com/download

## 2. Préparer une démonstration sans données sensibles
- Mettez Claude Desktop à jour.
- Préparez un dossier de test et des données fictives.
- Fermez les fenêtres privées, désactivez les notifications et ne saisissez aucun secret.
- Accordez les permissions macOS d'accessibilité et de capture lorsque Claude les demande. Redémarrez l'application si nécessaire.

## 3. Capturer la tâche
1. Dans Cowork, ouvrez le menu + de la zone de rédaction et choisissez l'option Record a skill. Autre chemin : Personnaliser > Compétences > Ajouter > enregistrer l'écran.
2. Lancez la capture. Gardez le micro actif si vous souhaitez expliquer les choix et les exceptions.
3. Réalisez une opération représentative, lentement et clairement. Expliquez les données à utiliser, les contrôles et les erreurs à éviter.
4. Arrêtez la capture avec Terminé. Une session dure environ dix minutes au maximum.
5. Claude analyse la démonstration et propose une compétence nouvelle ou une modification d'une compétence existante.

## 4. Examiner avant de sauvegarder
Ouvrez le contenu proposé. Vérifiez les étapes, les chemins de fichiers, les règles métier, les permissions et les éventuels scripts. Corrigez les instructions ambiguës. Enregistrez seulement si le résultat correspond à votre intention. Retrouvez ensuite la compétence dans Personnaliser > Compétences.

## 5. Exemple : traiter des factures depuis Excel
La vidéo illustre un scénario de 1 000 factures. Ce chiffre ne constitue pas une garantie de capacité ou de précision.
Créez d'abord un classeur fictif contenant les colonnes : identifiant, date, client, montant HT, TVA, montant TTC, devise et statut. Montrez à Claude comment reporter une ligne dans un modèle de facture de test, contrôler les montants et enregistrer le résultat sous un nom unique.
Précisez comment traiter une ligne incomplète, un doublon ou une différence de total. Ne demandez pas de créer de vraies écritures comptables ou d'envoyer des factures pendant la démonstration.

### Prompt de test à copier
> Utilise ma compétence de traitement des factures. Travaille uniquement sur une copie du classeur de test. Traite les trois premières lignes valides dans un dossier de sortie distinct. Vérifie les identifiants, les dates, la devise et les montants. Signale toute anomalie sans inventer de valeur. Ne modifie pas l'original, n'envoie aucune facture et ne valide aucune opération comptable. Présente un rapport des résultats et attends mon accord avant de traiter un autre lot.

## 6. Passer à un volume important
Testez trois lignes, puis un petit lot. Comparez les résultats aux données sources : nombre de lignes, doublons, totaux par devise, erreurs et fichiers générés. Pour des centaines de lignes, privilégiez une transformation structurée du tableur ou une intégration autorisée plutôt que des clics répétés lorsque cela est possible. Utilisez des lots, un journal et des points de reprise. Les quotas, les autorisations et les capacités des outils peuvent limiter l'exécution. Faites valider les documents par une personne compétente avant utilisation réelle.

## 7. Confidentialité
La capture peut inclure les autres applications visibles, les actions clavier/souris et la narration. Selon Anthropic, la vidéo et l'audio ne sont pas conservés après analyse, mais des captures d'écran restent dans la tâche Cowork. Supprimer cette tâche supprime ces captures selon les règles de rétention applicables. Ne partagez pas de données clients, mots de passe, clés API ou informations bancaires. Gardez les compétences contenant des procédures internes privées et vérifiez les paramètres de partage.

## 8. Alternative sans Mac
Créez une compétence personnalisée en décrivant la procédure par écrit à Claude. Demandez un fichier SKILL.md avec un nom, une description, les entrées, les étapes, les contrôles et les conditions d'arrêt. Suivez la documentation pour l'empaqueter et l'activer. Ce n'est pas la fonction d'enregistrement d'écran.

## Sources officielles
- https://support.claude.com/fr/articles/12512198-comment-creer-des-competences-personnalisees
- https://claude.com/changelog/record-a-skill
- https://support.claude.com/fr/articles/14128542-permettre-a-claude-d-utiliser-votre-ordinateur-dans-cowork
- https://github.com/anthropics/skills

Guide pédagogique : aucune opération de facturation réelle ni installation sur votre ordinateur n'a été exécutée.

**Avancées technologiques — Mulango IA**  
Abonnez-vous pour découvrir nos prochains guides IA.
