# 📡 RADAR — Crée ton agent de veille avec Claude Code

**Guide gratuit — Mulango IA · Avancées technologiques · 2 décembre 2026**

Tu as commenté **RADAR** sous notre vidéo ? Bienvenue ! Voici comment monter un agent de **veille documentaire**, qui consulte les achats d'actions déclarés par les dirigeants américains et te fournit un rapport, **sans placer d'ordre de bourse**.

👉 **[Copier le prompt complet RADAR](./PROMPT-RADAR.md)**  
👉 **[Configurer le message automatique Facebook](./AUTOMATISATION-META.md)**

> ⚠️ **C'est un outil éducatif et informatif, pas un conseiller financier.** Aucune IA ne sait garantir la hausse ou la baisse d'une action. Utilise un portefeuille **fictif** pour l'exemple et décide toi-même.

## Ce que fait RADAR en trois étapes

1. **Brancher les sources** : gratuitement, la recherche officielle [SEC EDGAR](https://www.sec.gov/edgar/search/) ; en option, l'API ou MCP **Quiver Quantitative** (selon les offres et les accès).
2. **Définir la règle de veille** : observer cinq entreprises américaines, vérifier les déclarations de transactions de leurs dirigeants, comparer avec un portefeuille inventé et formuler une alerte informative.
3. **Programmer la routine** : lorsque ton compte le permet, utiliser les **Cloud scheduled tasks** de Claude Code pour lancer RADAR chaque matin sans laisser le PC allumé.

## Étape 1 — Installer et ouvrir Claude Code

Consulte la documentation officielle : https://code.claude.com/docs/en/overview

- Utilise une version récente de Claude Code, depuis le terminal, Visual Studio Code, l'application Claude Desktop (onglet Code) ou le web.
- Connecte-toi à un compte ayant accès aux fonctionnalités nécessaires. Les tâches cloud et les outils peuvent être soumis à des restrictions de forfait, de déploiement ou d'organisation.
- **Ne connecte pas ton courtier ni un compte de trading à ce projet.** L'agent doit avoir un accès en lecture seule.

## Étape 2 — Choisir la source de données

### Option gratuite : SEC EDGAR

La [SEC](https://www.sec.gov/) est l'autorité américaine de régulation des marchés. **EDGAR** permet de rechercher gratuitement les déclarations publiques d'entreprises américaines.

1. Ouvre https://www.sec.gov/edgar/search/
2. Cherche l'une des cinq sociétés (nom, symbole boursier ou CIK).
3. Filtre le type de déclaration sur **Form 4** (déclarations de changements de participation d'initiés).
4. Vérifie la **date de l'opération**, le **nom du déclarant** et le **code de transaction**.
5. Pour les achats sur le marché ouvert, recherche généralement le code **P**, puis vérifie les précisions et éventuelles corrections dans le document original.
6. Copie **l'URL de la déclaration SEC**, pas seulement une capture d'écran.

La SEC couvre essentiellement les émetteurs et déclarations de son système américain : **ce n'est pas le système réglementaire de la Bourse de Paris**. Les données peuvent apparaître avec un délai, et une déclaration n'est jamais une preuve de performance future.

### Option payante : Quiver Quantitative

Site officiel : https://api.quiverquant.com/pricing/

- **Hobbyist : 30 USD/mois** pour une partie des données.
- **Trader : 75 USD/mois** pour les jeux de données « Insider Trading », notamment les déclarations Form 4 d'initiés.
- Quiver propose une interface API et une intégration MCP, mais la disponibilité des outils dépend **du niveau d'abonnement**.

**Ne paie rien si la consultation gratuite des Form 4 sur SEC EDGAR suffit à ton besoin.** Vérifie les prix sur le site de Quiver, car ils peuvent évoluer.

## Étape 3 — Configurer le prompt RADAR

Ouvre **[PROMPT-RADAR.md](./PROMPT-RADAR.md)**, copie le texte intégral dans Claude Code, puis remplace les cinq entreprises génériques par les sociétés américaines que tu souhaites suivre.

Dans le prompt, le portefeuille est explicitement **fictif** : capital simulé de 10 000 USD, positions imaginaires et **aucun courtier connecté**.

Demande d'abord à Claude Code **une recherche manuelle unique**. Lis le rapport et clique sur chaque source officielle. Un Form 4 peut inclure d'autres opérations qu'un achat sur marché ouvert : ne te fie pas au seul titre.

## Étape 4 — Programmer la veille chaque matin

La documentation de Claude Code indique que les **Cloud scheduled tasks** peuvent exécuter des routines dans le cloud même PC éteint, selon la disponibilité pour ton compte.

1. Dans Claude Code, utilise la commande **`/schedule`** lorsqu'elle est disponible, ou la section **tâches planifiées** de claude.ai/code / de l'application Desktop.
2. Demande : « Exécute RADAR chaque jour ouvré à **08:00 heure Africa/Lubumbashi** et produis un rapport fondé uniquement sur les Form 4 officiels. »
3. Précise le destinataire et le canal de notification pris en charge par **ton** environnement ; la disponibilité ne doit pas être supposée.
4. Relis le nom, la fréquence, le fuseau et les permissions avant de confirmer.
5. Lance un **test**. Vérifie aussi les jours suivants qu'une exécution a vraiment eu lieu.

L'accès cloud, les sources extérieures et les notifications peuvent être limités. Si une routine échoue, elle ne doit **pas** annoncer qu'aucune transaction n'a eu lieu : elle doit indiquer une erreur.

Documentation : https://code.claude.com/docs/en/overview

## Étape 5 — Exemple de rapport fictif

**Exemple de présentation uniquement — aucune transaction réelle :**

| Société | Déclaration Form 4 | Achat P vérifié ? | Dans le portefeuille fictif ? |
|---|---|---|---|
| Entreprise A (fictive) | Exemple pédagogique | Non vérifié | Oui |
| Entreprise B (fictive) | Exemple pédagogique | Non vérifié | Non |
| Entreprise C (fictive) | Exemple pédagogique | Non vérifié | Non |
| Entreprise D (fictive) | Exemple pédagogique | Non vérifié | Oui |
| Entreprise E (fictive) | Exemple pédagogique | Non vérifié | Non |

Les noms d'entreprises et chiffres de la vidéo sont fictifs : ils ne représentent **aucune performance, recommandation ni opération réelle**.

## Éviter le piège des connecteurs de trading

Certains outils, notamment **Liquid / Co-Invest**, permettent d'aller bien au-delà de la veille et d'interagir avec des marchés de produits dérivés, parfois avec levier.

**RADAR ne doit PAS y être connecté.** Même un mode simulation ne garantit pas que toutes les permissions et tous les points d'accès sont isolés. Le plus sûr, pour ce tutoriel, est de ne connecter **aucun outil permettant de passer un ordre**.

Le régulateur français AMF rappelle les risques de conseils inadaptés ou d'informations périmées produits par l'IA : https://protectepargne.amf-france.org/est-ce-que-l-intelligence-artificielle-peut-m-aider-dans-mes-investissements

## Le meilleur autre usage de RADAR : la veille concurrentielle

Adapte le prompt pour surveiller **les changements de prix publics, les offres et les recrutements** de tes concurrents, en respectant les conditions des sites. Ici, l'agent ne fournit que des **faits horodatés et des liens vérifiables**, sans gérer tes comptes ni effectuer d'achats.

## Checklist

- [ ] J'ai ouvert Claude Code avec les permissions appropriées.
- [ ] J'ai choisi SEC EDGAR **ou** un accès Quiver adapté.
- [ ] J'ai configuré exactement **cinq entreprises américaines**, ou utilisé les données fictives uniquement pour la démonstration.
- [ ] Aucun compte de courtage / aucun connecteur de trading n'est relié.
- [ ] Le prompt affiche des liens directs et distingue opération, dépôt et publication.
- [ ] J'ai réussi un **test manuel**.
- [ ] J'ai activé une tâche cloud seulement si l'accès et les notifications sont disponibles.
- [ ] Je comprends que le résultat n'est **pas un conseil en investissement**.

## Sources

- [SEC EDGAR — Recherche](https://www.sec.gov/edgar/search/)
- [SEC — Formulaires et recherche](https://www.sec.gov/search-filings)
- [Quiver API — Tarifs](https://api.quiverquant.com/pricing/)
- [Quiver — Datasets Insider Trades](https://api.quiverquant.com/)
- [Claude Code — Guide officiel](https://code.claude.com/docs/en/overview)
- [AMF — Limites de l'intelligence artificielle pour investir](https://protectepargne.amf-france.org/est-ce-que-l-intelligence-artificielle-peut-m-aider-dans-mes-investissements)

---

**Avancées technologiques · Mulango IA**  
Publication pédagogique indépendante. Ce guide ne constitue pas un conseil en investissement et ne réalise aucune transaction.
