# CIRCUIT — Concevoir son premier circuit électronique avec Claude et KiCad

> Guide pratique de **Mulango IA · Avancées technologiques**  
> Mot-clé de la vidéo : **CIRCUIT** · Mise à jour : 23 décembre 2026

Tu as une idée d'objet électronique ? Tu peux demander à Claude de t'aider à passer de l'idée au schéma, puis au circuit imprimé (PCB). Le logiciel KiCad permet de vérifier et de visualiser la carte, avant une éventuelle fabrication.

**Objectif de ce tutoriel :** dessiner une petite veilleuse à LED alimentée en 5 V, qui s'allume dans l'obscurité. Commence toujours sur un projet d'apprentissage, sans secteur 110/230 V.

## 1. Les outils de la vidéo

| Outil | Rôle | Accès |
| --- | --- | --- |
| KiCad | Schéma, placement des composants, routage, vue 3D et fichiers de fabrication | Gratuit et open source |
| Claude Code | Assistant qui interprète tes demandes et utilise les outils MCP | Accès Claude Code requis ; abonnement ou facturation selon l'offre |
| KiCAD MCP Server | Passerelle locale entre Claude et KiCad | Projet communautaire MIT, gratuit |
| JLCPCB | Exemple de fabricant de cartes nues ou assemblées | Fabrication et livraison payantes, sur devis |

- [Télécharger KiCad](https://www.kicad.org/download/)
- [Installer Claude Code (documentation officielle)](https://code.claude.com/docs/en/setup)
- [KiCAD MCP Server — dépôt original](https://github.com/mixelpixx/KiCAD-MCP-Server)
- [JLCPCB — devis](https://jlcpcb.com/quote)

Le dépôt cité dans la vidéo est celui de **mixelpixx**. Ce connecteur n'est pas une fonction intégrée à Claude ni un service officiel de KiCad. Il ne garantit pas qu'une carte générée sera fonctionnelle.

## 2. Installation sous Windows 10/11

### A. Installer les prérequis

1. Installe une version stable compatible de KiCad (9.x ou 10.x pour le connecteur décrit ici). Ouvre-le une première fois, accepte les bibliothèques de symboles et d'empreintes par défaut.
2. Installe [Git pour Windows](https://git-scm.com/download/win) et [Node.js LTS](https://nodejs.org/en/download) (une LTS récente, par exemple 24.x).
3. Installe Claude Code depuis la documentation ci-dessus, puis ouvre une nouvelle fenêtre PowerShell. Connecte-toi avec un compte disposant de l'accès nécessaire.

Dans PowerShell, vérifie :

```powershell
git --version
node --version
npm --version
claude --version
```

Si une commande n'est pas reconnue, termine l'installation correspondante et rouvre le terminal. L'installation de KiCad fournit également le Python adapté à son API : ne remplace pas cette version au hasard par un Python système.

### B. Télécharger et préparer le serveur MCP

La version **v2.10.0** du serveur est publiée et correspond à la famille KiCad 9/10. Nous fixons cette version pour éviter qu'un changement futur de compatibilité ne casse le tutoriel (le dépôt annonce un passage du développement à KiCad 11 en janvier 2027).

Dans PowerShell, place-toi dans ton dossier personnel :

```powershell
cd $HOME
git clone --branch v2.10.0 https://github.com/mixelpixx/KiCAD-MCP-Server.git
cd KiCAD-MCP-Server
git describe --tags --always
```

Consulte le fichier `setup-windows.ps1` et le [guide Windows du dépôt à cette version](https://github.com/mixelpixx/KiCAD-MCP-Server/blob/v2.10.0/README.md#windows-1011). N'exécute que le code provenant du dépôt identifié. Lance ensuite le préparateur du projet en mode configuration manuelle :

```powershell
.\setup-windows.ps1 -ClientType manual
```

Il cherche KiCad, prépare les dépendances et compile le serveur. À la fin, vérifie les diagnostics et l'existence des fichiers :

```powershell
Test-Path .\dist\index.js
Test-Path .\windows-mcp-config.json
```

Les deux commandes doivent donner `True`. Si Windows bloque le script, ne désactive pas globalement les protections : lis la raison et suis le [dépannage Windows](https://github.com/mixelpixx/KiCAD-MCP-Server/blob/v2.10.0/docs/WINDOWS_TROUBLESHOOTING.md). Si Node ou Python échoue, corrige le prérequis avant de poursuivre.

### C. Relier Claude Code et KiCad

Pour une première expérience, garde le serveur limité à un dossier de test. Il faut distinguer le dossier du connecteur et celui de ton projet électronique.

Toujours depuis le dossier KiCAD-MCP-Server, exécute :

```powershell
$McpConfig = (Resolve-Path .\windows-mcp-config.json).Path
$Projet = Join-Path $HOME "CIRCUIT-Veilleuse"
New-Item -ItemType Directory -Path $Projet -Force | Out-Null
cd $Projet
if (Test-Path .\.mcp.json) {
    Write-Host "Configuration existante : fusionne uniquement l'entrée kicad."
} else {
    Copy-Item $McpConfig .\.mcp.json
}
claude mcp list
```

Si un fichier `.mcp.json` existait déjà, ouvre les deux fichiers dans ton éditeur, fusionne uniquement l'entrée `kicad` sous `mcpServers`, sans écraser tes autres serveurs. Les chemins générés correspondent à ton PC ; il ne faut pas publier ce fichier local sur GitHub.

Ouvre Claude Code avec `claude` dans ce dossier, approuve le serveur **uniquement si tu as contrôlé son origine et son contenu**, et saisis `/mcp` pour voir son état. Teste avec cette demande :

> Utilise le serveur MCP kicad pour vérifier sa disponibilité et lister les outils de lecture de projet et de vérification. Ne crée ni ne modifie encore aucun fichier. Si le serveur n'est pas connecté, indique précisément l'erreur.

Le serveur doit être connecté et les outils accessibles. Sinon, arrête-toi au diagnostic.

**Si tu utilises Claude Desktop plutôt que Claude Code :** le script a généré `windows-mcp-config.json`. Dans `%APPDATA%\Claude\claude_desktop_config.json`, fusionne seulement son entrée `kicad` avec tes connecteurs existants (fais une sauvegarde d'abord). Ferme complètement puis rouvre Claude Desktop. La configuration Desktop est distincte de celle de Claude Code.

### D. Mac et Linux

Les chemins Python et l'installation sont différents. Suis les sections [macOS](https://github.com/mixelpixx/KiCAD-MCP-Server/blob/v2.10.0/README.md#macos) ou [Linux](https://github.com/mixelpixx/KiCAD-MCP-Server/blob/v2.10.0/README.md#linux-ubuntudebian) du dépôt. Ne transpose pas les chemins Windows. Pour apprendre sans MCP, tu peux aussi suivre le [tutoriel officiel KiCad](https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html) et utiliser Claude comme conseiller, en réalisant les opérations manuellement.

## 3. Le premier projet : une veilleuse qui s'allume dans le noir

La chaîne de conception :

```
Idée → Cahier des charges → Schéma → Revue électrique
     → PCB → Contrôle du routage → Vue 3D → Fichiers de fabrication
```

Ce projet pédagogique utilise uniquement une alimentation continue de **5 V isolée et limitée en courant**, une LED visible, une résistance adaptée, une photorésistance (LDR) et un dispositif de commutation compatible. Il ne reprend pas un schéma prétendument validé par la vidéo : celui-ci devra être conçu et vérifié sur ton poste.

### Étape 1 — Donner une bonne consigne à Claude

Copie ce prompt dans Claude Code :

```text
Tu es mon assistant de conception électronique pédagogique. Avec KiCad
et le serveur MCP kicad, aide-moi à concevoir une veilleuse qui allume une
LED lorsque la lumière ambiante diminue.

Contraintes : alimentation CC 5 V isolée, limitée en courant, pour une
maquette d'apprentissage ; LED basse puissance, capteur de lumière,
composants ordinaires et faciles à souder. Aucune connexion au secteur.

Commence par proposer un schéma de principe, les composants et leurs
références précises avec fiches techniques, leurs limites électriques,
les calculs justifiés et le fonctionnement attendu dans le noir et
dans la lumière. Indique les décisions à valider et ce que tu ignores.

Ne crée aucun fichier avant mon accord. Ne commande aucun composant.
Ne modifie rien en dehors du dossier CIRCUIT-Veilleuse.
```

Vérifie la polarité, le brochage réel (attention aux composants dont les boîtiers se ressemblent), les tensions, la résistance de limitation de courant, la puissance dissipée et la plage de réglage du seuil lumineux. Un calcul de résistance de LED dépend notamment de sa tension directe réelle et du courant choisi ; ne réutilise pas mécaniquement une valeur proposée pour une autre LED.

### Étape 2 — Le schéma KiCad

Après avoir validé la proposition, demande :

```text
Crée dans ce dossier un projet KiCad nommé Veilleuse. Dessine le schéma
à partir du cahier des charges validé. Nomme les nets, annote les
composants et associe uniquement des empreintes vérifiées à partir des
références retenues. Enregistre le projet, puis donne la liste des
modifications et les points restant à vérifier. Ne lance pas la fabrication.
```

Tu dois retrouver trois fichiers principaux : `Veilleuse.kicad_pro` (projet), `Veilleuse.kicad_sch` (schéma) et, au moment de la réalisation du PCB, `Veilleuse.kicad_pcb`.

Ouvre le schéma dans KiCad et contrôle toutes les connexions. Le serveur peut modifier les fichiers directement : enregistre et ferme l'éditeur concerné avant une modification externe, puis rouvre le fichier et compare. Garde une copie intacte de chaque étape.

### Étape 3 — Vérifier l'électricité avant le routage

Dans l'éditeur de schéma, lance le contrôle **ERC** (Electrical Rules Checker). Demande à Claude :

```text
Analyse le schéma et les résultats de l'ERC. Pour chaque erreur ou
avertissement, explique la cause et la correction envisagée. Vérifie
également les tensions, courants, polarités, brochages et empreintes
d'après les fiches techniques. Ne masque pas les alertes. Attends
ma validation avant de modifier le circuit.
```

Un ERC sans erreur ne prouve pas que le circuit fonctionne. Une simulation SPICE, si les modèles fiables existent, peut compléter la revue. Ne présente pas une simulation comme un essai matériel. Pour un débutant, fais valider le montage par une personne compétente.

### Étape 4 — Du schéma au PCB

Une fois le schéma validé, ouvre l'éditeur de PCB puis **Outils → Mettre à jour le PCB à partir du schéma** (F8). Demande ensuite :

```text
Prépare un PCB simple pour la veilleuse 5 V validée. Propose un placement
lisible, accessible au montage et compatible avec les règles du fabricant.
Place le capteur en zone dégagée et identifie clairement les polarités.
Relie les composants selon le schéma validé. Présente la carte, les nets
non connectés s'il en reste, les règles appliquées et le rapport DRC.
N'exporte rien pour une commande tant que je n'ai pas validé la revue.
```

Dans KiCad, vérifie manuellement les positions, empreintes, pistes, contour fermé sur `Edge.Cuts`, dimensions, lisibilité des marquages et correspondance avec les composants physiques. Lance le **DRC** (Design Rule Checker) depuis le menu Inspection ; corrige les défauts sans désactiver les règles pour obtenir artificiellement un bon rapport.

Utilise la **vue 3D** pour examiner la carte et les collisions éventuelles. Un modèle 3D manquant n'implique pas forcément une erreur électrique ; une belle vue 3D ne garantit pas la validité non plus.

## 4. Préparer la fabrication (seulement après validation)

Avant d'envoyer quoi que ce soit à une usine :

- [ ] Schéma et fonctionnement examinés par une personne compétente.
- [ ] ERC et DRC sans erreur ; avertissements compris et résolus ou justifiés.
- [ ] Empreintes vérifiées par comparaison avec les dimensions réelles et les fiches techniques.
- [ ] Alimentation 5 V, polarités et limites électriques validées.
- [ ] Aucun net oublié ; contour, dimensions et règles du fabricant contrôlés.
- [ ] Si possible, prototype de faible puissance essayé sur plaque d'expérimentation sous supervision.
- [ ] Sauvegarde du projet éditable.

Dans l'éditeur PCB, exporte les **Gerber** (couches cuivre, masque, sérigraphie, contour selon la configuration) et les fichiers de perçage **Excellon**. Vérifie le dossier de sortie dans le visualiseur Gerber avant de le compresser en ZIP.

Documentation du fabricant : [Générer les Gerber et perçages avec KiCad 9](https://jlcpcb.com/help/article/how-to-generate-gerber-and-drill-files-in-kicad-9).

Si tu veux uniquement les cartes nues, ces fichiers servent à la fabrication du PCB. Pour un assemblage en usine (PCBA), il faut aussi la nomenclature **BOM** (composants et références) et le fichier **CPL/Pick & Place** (positions et orientations), ainsi qu'une revue des pièces choisies par le fabricant. Voir [FAQ assemblage JLCPCB](https://jlcpcb.com/help/article/pcb-assembly-faqs).

## 5. Commander ou demander un devis

1. Rendez-vous sur [JLCPCB](https://jlcpcb.com/quote) ou chez un fabricant local.
2. Téléverse **uniquement** le ZIP de fabrication de ton projet si tu acceptes de le communiquer au fabricant.
3. Vérifie son aperçu, les dimensions, la quantité, les matériaux et les options.
4. Compare carte nue et carte assemblée ; pour débuter, une petite quantité suffit.
5. Renseigne la destination réelle, par exemple Lubumbashi, RDC, puis examine transport, taxes éventuelles, composants, assemblage et délai annoncé avant de payer.

Le prix et le délai cités dans une vidéo ne sont pas des garanties. Le coût total dépend du pays de livraison et des options choisies. Le logiciel gratuit n'implique pas une fabrication ou une livraison gratuite. Pour la commande, suis le [guide officiel du fabricant](https://jlcpcb.com/help/article/how-do-i-place-an-order).

## 6. Monter et vérifier la veilleuse

Si tu as commandé une carte nue, les composants doivent être achetés et montés séparément. Si tu débutes en soudure, fais-toi assister et utilise un poste adapté, ventilé et protégé.

Hors tension, vérifie les composants, les polarités et les ponts de soudure. Avant le premier essai, contrôle l'absence de court-circuit entre l'alimentation et la masse. Utilise une alimentation 5 V à limitation de courant adaptée, sous supervision si nécessaire. Vérifie que la LED s'allume dans le noir et s'éteint en lumière. En cas de chauffe anormale, courant inattendu ou fonctionnement incohérent, coupe l'alimentation et fais revoir le montage. Ne raccorde jamais ce projet au secteur.

## 7. Problèmes fréquents

| Problème | Action |
| --- | --- |
| `claude` introuvable | Ouvre un nouveau terminal après installation ; consulte l'aide officielle Claude Code. |
| MCP déconnecté | Vérifie `claude mcp list`, `/mcp`, les chemins dans la configuration et les diagnostics. Le projet doit être ouvert depuis son dossier. |
| `pcbnew` introuvable | Vérifie la version et le Python fourni avec KiCad ; relance le script du connecteur plutôt que d'installer un module au hasard. |
| Symboles ou empreintes absents | Ouvre KiCad et initialise les bibliothèques officielles ; vérifie la version. |
| Modifications non visibles | Sauvegarde et ferme l'éditeur avant modification externe, rouvre le projet et compare les fichiers. |
| ERC/DRC en erreur | Reviens au dernier état sain, comprends et corrige la cause ; n'efface pas simplement les alertes. |
| Claude ne trouve pas certains outils | Confirme que le serveur fonctionne et demande la découverte des outils ; vérifie la documentation de la version installée. |

Pour retirer le connecteur de ce projet, supprime **seulement** son entrée `kicad` dans `.mcp.json`, puis relance Claude Code. Ne supprime pas tes fichiers KiCad.

## 8. Pour aller plus loin

- [Premiers pas KiCad 10](https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html)
- [Documentation Claude Code : MCP](https://code.claude.com/docs/en/mcp)
- [Version v2.10.0 du connecteur original et ses instructions](https://github.com/mixelpixx/KiCAD-MCP-Server/tree/v2.10.0)
- [Guide de fabrication JLCPCB](https://jlcpcb.com/help/article/how-to-generate-gerber-and-drill-files-in-kicad-9)

**Important :** ce tutoriel s'appuie sur les instructions des projets et du fabricant ; aucune carte physique n'a été testée dans le cadre de ce guide. L'IA t'aide à concevoir, mais elle ne remplace ni la validation électronique ni l'expertise nécessaire avant la fabrication.

---

**Mulango IA · Avancées technologiques**  
Abonne-toi pour découvrir des usages concrets de l'intelligence artificielle, de la programmation et de l'électronique.
