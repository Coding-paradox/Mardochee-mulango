# BLOOM — Utiliser OpenBB avec Claude pour analyser les données financières

**Mulango IA · Avancées technologiques** | 29 décembre 2026

Tu veux interroger des données économiques, consulter des cours, comprendre l'évolution d'un indice ou lire un rapport d'entreprise depuis une IA ? Ce guide t'explique comment connecter **OpenBB** à Claude Desktop avec le protocole MCP, puis comment vérifier les réponses obtenues.

> Ce n'est pas un terminal Bloomberg gratuit à l'identique. OpenBB est un outil open source qui relie des sources de données à des applications ; il ne possède pas toutes les données de Bloomberg, ni ses flux professionnels en temps réel. Certains fournisseurs exigent des clés, des licences ou des abonnements. Ce guide est éducatif et ne constitue pas un conseil en investissement. Aucun achat, vente ou ordre de bourse n'est effectué.

## Sommaire

1. [Comprendre OpenBB et MCP](#1-comprendre-openbb-et-mcp)
2. [Installer les outils](#2-installer-les-outils)
3. [Connecter OpenBB à Claude Desktop](#3-connecter-openbb-à-claude-desktop)
4. [Poser les premières questions](#4-poser-les-premières-questions)
5. [Sources disponibles et limites](#5-sources-disponibles-et-limites)
6. [Dépannage et confidentialité](#6-dépannage-et-confidentialité)

## 1. Comprendre OpenBB et MCP

OpenBB (*Open Data Platform*) propose des connecteurs pour interroger des fournisseurs de données économiques et financières. MCP (*Model Context Protocol*) permet à un assistant IA d'appeler ces outils au moment de répondre.

```text
Ta question dans Claude Desktop
           ↓
Serveur MCP OpenBB (sur ton ordinateur)
           ↓
Sources publiques / fournisseurs autorisés
           ↓
Données structurées et références
           ↓
Claude explique, organise et résume
```

Le serveur local n'est pas le modèle Claude lui-même. Il récupère des informations, tandis que Claude les interprète. Il faut généralement Internet pour les flux de données, même si le serveur MCP tourne sur ta machine. Claude peut aussi avoir ses propres limites d'abonnement, de confidentialité et d'utilisation.

**Mise à jour importante par rapport au Reel :** OpenBB Python V5 a modifié ses connecteurs. Yahoo Finance (`openbb-yfinance`) n'est plus fourni dans V5 ; certains anciens tutoriels utilisent V4. La configuration ci-dessous utilise V5 avec des sources alternatives documentées (Cboe pour certains cours retardés, SEC EDGAR pour les rapports, BCE, FMI et Deribit). Elle n'est pas une promesse d'accès à chaque source citée dans le Reel. Ne mélange pas les anciennes extensions V4 et le nouveau noyau 2.x.

- Projet : [OpenBB-finance/OpenBB](https://github.com/OpenBB-finance/OpenBB)
- Documentation : [OpenBB Python V5](https://docs.openbb.co/odp/python)
- Changements de version : [Migration V4 vers V5](https://docs.openbb.co/odp/python/migration-from-v4)

## 2. Installer les outils

### Prérequis

- PC Windows 10/11 ou macOS compatible avec Claude Desktop.
- [Claude Desktop](https://claude.com/download), à jour et connecté à un compte permettant les outils MCP locaux.
- Connexion Internet pour installer les packages et obtenir les données publiques.
- L'outil **uv**, qui installe et lance les packages Python dans un environnement isolé. Il n'est pas nécessaire d'installer tous les packages dans ton Python global.

### A. Installer uv sous Windows

Ouvre PowerShell et exécute :

```powershell
winget install --id=astral-sh.uv -e
```

Ferme puis rouvre PowerShell et vérifie :

```powershell
uv --version
uvx --version
uv python install 3.12
```

Python 3.12 est un choix de référence pour ce guide. OpenBB MCP V5 exige Python 3.10 ou plus récent. Si tu utilises macOS avec Homebrew, la commande d'installation est `brew install uv`. Pour les autres systèmes ou si WinGet est indisponible, utilise la [documentation officielle Astral](https://docs.astral.sh/uv/getting-started/installation/).

### B. Vérifier le serveur avant de modifier Claude

Le serveur est publié sous le nom `openbb-mcp-server`. Les packages de données sont distincts. Nous épinglons des versions publiées sur PyPI de la famille V5 afin de limiter les conflits avec de vieux tutoriels.

Dans PowerShell, colle la ligne :

```powershell
uvx --python 3.12 --from "openbb-mcp-server==2.0.1" --with "openbb-cboe==2.0.0" --with "openbb-ecb==2.0.0" --with "openbb-sec==2.0.0" --with "openbb-deribit==2.0.0" --with "openbb-imf==3.0.0" openbb-mcp --help
```

Au premier lancement, uv télécharge les dépendances ; laisse cette opération se terminer. Le résultat attendu est l'aide du programme `openbb-mcp`, qui présente les options du serveur (notamment `--transport` et `--tool-discovery`). Cela valide le démarrage du logiciel, pas la disponibilité de chaque fournisseur.

**Vérification du guide :** le 29/12/2026, les versions ci-dessus se sont installées dans un environnement Linux/Python 3.12 isolé et le serveur a répondu au protocole MCP. La découverte a retourné les cinq catégories prévues : Cboe (28 outils), BCE (22), SEC (40), Deribit (48) et FMI (29), soit 167 outils de données déclarés. L'environnement de test utilisait un proxy SOCKS et a nécessité en plus le paquet `socksio` (voir dépannage). Le test n'a pas interrogé de flux boursier ni connecté un compte Claude Desktop ; les résultats de chaque fournisseur restent à vérifier sur ton PC.

Les packages sont disponibles depuis les pages PyPI de [MCP](https://pypi.org/project/openbb-mcp-server/2.0.1/), [Cboe](https://pypi.org/project/openbb-cboe/2.0.0/), [BCE](https://pypi.org/project/openbb-ecb/2.0.0/), [SEC](https://pypi.org/project/openbb-sec/2.0.0/), [Deribit](https://pypi.org/project/openbb-deribit/2.0.0/) et [FMI](https://pypi.org/project/openbb-imf/3.0.0/).

## 3. Connecter OpenBB à Claude Desktop

### A. Ouvrir la configuration

Dans Claude Desktop, accède aux réglages des serveurs MCP locaux. Selon la version, ils se trouvent dans **Paramètres → Application de bureau → Extensions → Gérer** ou **Paramètres → Développeur**, section « Cet ordinateur ».

Si le bouton **Edit Config / Modifier la configuration** apparaît, utilise-le. Pour une installation classique Windows, le fichier de configuration manuelle est généralement :

```text
%APPDATA%\Claude\claude_desktop_config.json
```

Tu peux ouvrir le dossier avec `Win + R`, saisir `%APPDATA%\Claude`, puis Entrée. Sur macOS, le chemin traditionnel est `~/Library/Application Support/Claude/claude_desktop_config.json`. Utilise de préférence les réglages de l'application pour trouver le bon fichier.

**Fais une copie de sauvegarde** du fichier existant avant toute modification. S'il contient déjà des serveurs MCP, conserve-les : ajoute seulement l'entrée `openbb-mcp` dans l'objet `mcpServers`. Ne remplace pas toute ta configuration.

### B. Coller la configuration JSON

Si tu n'as encore aucun serveur dans ce fichier, tu peux utiliser l'exemple complet :

```json
{
  "mcpServers": {
    "openbb-mcp": {
      "command": "uvx",
      "args": [
        "--python", "3.12",
        "--from", "openbb-mcp-server==2.0.1",
        "--with", "openbb-cboe==2.0.0",
        "--with", "openbb-ecb==2.0.0",
        "--with", "openbb-sec==2.0.0",
        "--with", "openbb-deribit==2.0.0",
        "--with", "openbb-imf==3.0.0",
        "openbb-mcp",
        "--transport", "stdio",
        "--allowed-categories", "cboe,ecb,sec,deribit,imf",
        "--tool-discovery"
      ]
    }
  }
}
```

Cette configuration démarre le serveur comme processus local. Le transport `stdio` permet à Claude de communiquer directement avec lui, sans exposer de port réseau. Les catégories restreignent les sources servies ; la découverte permet de chercher les outils nécessaires plutôt que de charger toutes les descriptions dans chaque conversation. Cela ne transforme pas le serveur complet en système strictement en lecture seule : il contient aussi `install_skill`, capable d'écrire des fichiers. Refuse cet outil et les modifications de fichiers dans le cadre de ce guide.

Si Claude ne trouve pas `uvx`, exécute `(Get-Command uvx).Source` dans PowerShell. Remplace la valeur de `"command"` dans le JSON par le chemin retourné. Dans un JSON, chaque barre oblique inverse doit être doublée (exemple fictif : `"C:\\Users\\TON_NOM\\.local\\bin\\uvx.exe"`).

Vérifie que ton JSON est valide. Dans PowerShell, par exemple :

```powershell
Get-Content "$env:APPDATA\Claude\claude_desktop_config.json" -Raw | ConvertFrom-Json | Out-Null
```

Si tu as trouvé le fichier à un autre emplacement, adapte le chemin. Les guillemets et virgules doivent être corrects ; pas de virgule après le dernier élément.

### C. Redémarrer et vérifier

1. Quitte complètement Claude Desktop (y compris depuis la zone de notification s'il y reste).
2. Relance l'application. Le premier démarrage MCP peut prendre quelques instants.
3. Dans la liste des serveurs locaux, vérifie qu'`openbb-mcp` est connecté.
4. Dans un nouveau chat, demande à Claude quels outils OpenBB sont réellement disponibles. Selon l'interface, tu peux être invité à autoriser les appels : n'autorise que les opérations de lecture attendues.
5. Commence par une seule requête, puis vérifie la source.

**Tu utilises Claude Code ?** La méthode ci-dessus concerne Claude Desktop. Pour Claude Code, utilise sa propre configuration MCP et la commande documentée `claude mcp add` ; n'assume pas que les deux applications partagent automatiquement leurs réglages. Pour un client qui accepte MCP HTTP, OpenBB documente également un serveur local à `http://127.0.0.1:8001/mcp`. Ne le rends pas accessible sur Internet pour contourner la configuration Desktop.

Références : [MCP OpenBB V5](https://docs.openbb.co/odp/python/extensions/interface/openbb-mcp) · [Claude Desktop et les serveurs locaux](https://support.claude.com/fr/articles/10949351-demarrage-avec-les-serveurs-mcp-locaux-sur-claude-desktop).

## 4. Poser les premières questions

Pour commencer, copie cette instruction dans Claude :

```text
Utilise le serveur MCP openbb-mcp. Identifie d'abord les fournisseurs
et les outils de lecture disponibles dans ma configuration. Ne réponds
pas à partir de ta mémoire si je demande une valeur de marché ou une donnée
économique. Utilise uniquement les sources accessibles et indique le nom de
l'outil appelé, le fournisseur, la date de la donnée, l'unité, la devise,
et le lien vers la source originale lorsque disponible. Si une donnée manque
ou si un appel échoue, dis-le clairement. N'appelle jamais install_skill, n'écris aucun fichier. Ne passe aucun ordre, ne fournis
aucune recommandation personnalisée d'achat ou de vente.
```

### Exemple 1 — Consulter un cours d'action

```text
À l'aide d'OpenBB, recherche le dernier cours disponible de NVIDIA (NVDA)
sur Cboe. Indique le prix, la devise, l'heure et le fuseau de la cotation,
et précise si les données sont retardées ou si le marché est fermé.
Ne me donne pas de recommandation d'investissement.
```

Avec cette installation minimale, le nom documenté de la route est `cboe.equity.quote` (outil MCP généralement `cboe_equity_quote`). Utilise l'outil découvert et valide le symbole. Le prix retourné n'est pas nécessairement le cours négociable à l'instant de la réponse.

### Exemple 2 — Lire les risques d'une entreprise

```text
Trouve le dernier rapport annuel 10-K de Tesla (TSLA) via SEC EDGAR.
Donne sa période comptable, sa date de dépôt et le lien EDGAR.
Lis la rubrique Risk Factors et résume les cinq principaux risques que
le rapport décrit. Distingue les déclarations du document de ton interprétation.
Si tu ne peux pas lire la rubrique, ne l'invente pas.
```

Le connecteur SEC documente notamment `company_filings` et `risk_factors` dans son espace `sec`. Vérifie le dépôt directement sur [SEC EDGAR](https://www.sec.gov/edgar/search/). Le rapport est un document public, mais ses risques ne préjugent pas du rendement futur de l'action.

### Exemple 3 — Suivre un indicateur économique

```text
Avec les outils BCE d'OpenBB, récupère les taux directeurs de la
Banque centrale européenne. Sépare le taux de dépôt, le taux de
refinancement et le taux de prêt marginal. Donne les dates d'effet,
les unités en pourcentage et le lien officiel du jeu de données.
Explique les différences en termes simples.
```

La BCE publie des séries économiques à travers [son portail de données](https://data.ecb.europa.eu/). Demande les taux et dates réels, pas les chiffres affichés dans un ancien Reel.

### Exemple 4 — Étudier les données Bitcoin

```text
Recherche les données publiques disponibles concernant un indice Bitcoin
avec le connecteur Deribit. Identifie exactement l'indice, l'unité et la
période. Compare les valeurs historiques sur une période définie et
explique la méthode de calcul de la variation. Ne confonds pas l'indice
avec un prix spot d'une autre bourse et ne propose aucun trade.
```

Deribit est une source pour ses propres données publiques ; ce n'est pas un cours universel de Bitcoin. Les contrats dérivés, l'indice et un prix au comptant n'ont pas nécessairement la même valeur.

### Exemple 5 — Explorer l'économie de la RDC

```text
Utilise la source FMI d'OpenBB pour trouver une série documentée de
croissance du PIB réel de la République démocratique du Congo.
Précise le code du pays, la définition, la fréquence, la période, l'unité,
la date de mise à jour et les années estimées ou projetées.
Présente les valeurs disponibles sans inventer les années manquantes.
```

Vérifie les métadonnées et la provenance sur le [portail officiel du FMI](https://data.imf.org/). Une prévision du FMI n'est pas une mesure définitive.

## 5. Sources disponibles et limites

Les fournisseurs ci-dessous sont déclarés dans la documentation OpenBB V5. Leur disponibilité dépend des endpoints, des conditions d'accès, des éventuelles limitations régionales et de leurs règles de réutilisation. Une extension installée ne garantit pas que chaque requête réussira.

| Source | Package V5 | Clé nécessaire ? | Usage |
| --- | --- | --- | --- |
| Cboe | openbb-cboe | Non | Cours retardés, indices et marchés dérivés |
| SEC EDGAR | openbb-sec | Non | Rapports publics d'entreprises américaines |
| Banque centrale européenne | openbb-ecb | Non | Taux et statistiques européennes |
| Deribit | openbb-deribit | Non | Marchés et indices crypto publiés par la plateforme |
| FMI | openbb-imf | Non | Statistiques macroéconomiques internationales |
| Fed | openbb-federal-reserve | Non | Publications de la Réserve fédérale |
| FINRA | openbb-finra | Non | Données publiques de marché et d'obligations |
| OCDE | openbb-oecd | Non | Statistiques et séries économiques |
| Nasdaq | openbb-nasdaq | Non | Données du site public, couverture variable |
| TMX | openbb-tmx | Non | Marchés canadiens (connecteur non officiel) |
| JODI | openbb-jodi | Non | Statistiques pétrole et gaz |
| Fama-French | openbb-famafrench | Non | Facteurs de recherche financière |
| FRED | openbb-fred | Oui | Séries économiques américaines et internationales |
| EIA | openbb-us-eia | Oui | Statistiques énergétiques |
| BLS | openbb-bls | Facultative selon la documentation | Marché du travail américain |
| CFTC | openbb-cftc | Facultative selon la documentation | Données réglementaires de marchés dérivés |
| Gouvernement américain | openbb-government-us | Facultative selon la source | Congrès, Trésor, agriculture |

Ce tableau ne signifie pas que tous ces fournisseurs sont installés dans la configuration de départ. Celle-ci en installe **cinq**, sans clé selon leurs fiches. Pour ajouter un fournisseur V5, ajoute une paire `"--with", "nom-du-package"` avant `"openbb-mcp"` dans les arguments JSON (choisis une version compatible), ajoute le nom de sa catégorie à la liste autorisée et redémarre Claude. Pour les fournisseurs nécessitant une clé, suis la documentation de leurs identifiants et crée la clé dans le service officiel seulement si nécessaire. Ne place pas de secret dans un fichier publié.

Pour le cas Yahoo Finance montré dans le Reel : `openbb-yfinance` appartient à V4 et n'est pas compatible avec `openbb-core` 2.x. Si tu dois maintenir une ancienne installation V4, conserve son environnement séparé, suis sa [documentation V4](https://docs.openbb.co/odp/v4/python/extensions/interface/openbb-mcp) et vérifie ses risques et conditions d'accès. Le présent guide ne recommande pas une rétrogradation simplement pour retrouver un connecteur disparu.

[Liste actuelle des fournisseurs et identifiants](https://docs.openbb.co/odp/python/extensions/providers) · [Configuration des clés](https://docs.openbb.co/odp/python/user-guide/credentials).

## 6. Dépannage et confidentialité

| Symptôme | Que vérifier |
| --- | --- |
| uvx non reconnu | Redémarre PowerShell, vérifie le PATH et utilise le chemin absolu dans le JSON si besoin |
| Serveur bloqué au démarrage | Lance d'abord la commande de test avec `--help` ; vérifie l'installation des packages et Python |
| JSON invalide | Restaure la copie, puis ajoute seulement ton nouveau serveur ; vérifie la syntaxe |
| Erreur SOCKS : socksio absent | Si ton réseau utilise un proxy SOCKS, ajoute `"--with", "socksio"` avant `"openbb-mcp"` dans les arguments JSON, ou `--with socksio` dans le test PowerShell ; ne désactive pas les protections réseau |
| Aucun outil financier | Vérifie que les packages des fournisseurs sont bien installés et que leurs catégories sont autorisées |
| Ancien tutoriel : chemin d'outil introuvable | Vérifie V4/V5 ; demande à Claude de découvrir le nom réel de l'outil |
| Erreur 401/403 | Clé ou permission manquante ; consulte le fournisseur, ne contourne pas ses contrôles |
| Erreur 429 | Limite de requêtes ; attends et réduit la fréquence |
| Donnée vide ou ancienne | Vérifie symbole, période, source, marché fermé, éventuel retard ou panne |
| Aucune connexion côté Claude | Quitte complètement l'application et consulte les journaux MCP |

Les journaux de Claude Desktop sont généralement dans `%LOCALAPPDATA%\Claude\logs` sous Windows. Le fichier `mcp.log` et le journal du serveur concerné aident à identifier l'erreur. Masque toute information privée ou clé avant de partager un extrait.

**Bonnes pratiques :**

- Installe uniquement depuis les paquets officiels et lis leurs conditions ; vérifie les noms pour éviter les imitations.
- Garde le serveur en `stdio` pour Claude Desktop. Si tu utilises HTTP localement, lie-le à `127.0.0.1` ; ne l'ouvre pas au réseau public.
- N'ajoute aucune extension de courtage, portefeuille personnel ou exécution d'ordres pour ce tutoriel.
- Ne fournis pas de clé de courtier, identifiant bancaire, mot de passe ou document confidentiel à Claude.
- Bien que le processus MCP soit local, les résultats utilisés dans la conversation peuvent être envoyés au fournisseur IA. Respecte les conditions de licence des données, y compris pour des captures ou une republication publique.
- Vérifie tout chiffre important auprès du fournisseur d'origine. Exige systématiquement la date, le fuseau horaire, le type de donnée, la devise, l'unité et la source. Ne confonds pas prix de clôture, prix retardé et prix réellement négociable.
- Pour retirer le serveur, supprime uniquement son entrée `openbb-mcp` du fichier JSON, conserve les autres serveurs et redémarre Claude. Ne supprime pas arbitrairement l'ensemble des fichiers de configuration.

---

**Merci d'avoir commenté BLOOM !** 📊

L'objectif est d'apprendre à mieux interroger et vérifier des informations financières, non de remplacer le jugement d'un professionnel ou de garantir un accès gratuit à toutes les données des marchés.

Abonne-toi à **Avancées technologiques** pour davantage de guides pratiques.

*Mulango IA*
