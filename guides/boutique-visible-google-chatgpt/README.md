# 🛍️ BOUTIQUE : 11 outils pour que les clients te trouvent sur Google (et dans les IA)

**Par Avancées technologiques (MARILTECH)** · Vérifié le 27 décembre 2026

Ta boutique est ouverte, mais personne ne la trouve sur Google ? Suis les 5 étapes dans l'ordre. Commence par la première : elle marche **même sans site web**.

## 1️⃣ Existe

| N° | Outil | À quoi ça sert | Lien |
| --- | --- | --- | --- |
| 1 | **Google Business Profile** | Ta boutique sur Google et sur Maps. Gratuit, même sans site web | https://business.google.com/ |

Il faut un compte Google et une vérification par Google. C'est fait pour les commerces qui **reçoivent des clients ou vont chez eux**, pas pour une activité uniquement en ligne.

## 2️⃣ Écoute tes clients

| N° | Outil | À quoi ça sert | Lien |
| --- | --- | --- | --- |
| 2 | **Google Trends** | Voir si une recherche monte ou descend | https://trends.google.com/ |
| 3 | **Keyword Planner** | Voir quels mots sont beaucoup recherchés | https://ads.google.com/home/tools/keyword-planner/ |
| 4 | **AnswerThePublic** | Voir les questions que les gens posent | https://answerthepublic.com/ |
| 5 | **Ubersuggest** | Trouver des idées de mots proches | https://neilpatel.com/ubersuggest/ |

- **Keyword Planner** demande un compte Google Ads complet, souvent avec des informations de paiement. Tu n'as pas besoin de payer une publicité : **ne lance aucune campagne active** si tu ne veux rien dépenser.
- **AnswerThePublic** et **Ubersuggest** sont payants, avec seulement quelques recherches gratuites (souvent 1 à 3 par jour selon les tests). Vérifie ce qui est proposé au moment où tu les ouvres, et **n'entre pas ta carte bancaire** juste pour essayer.

## 3️⃣ Répare ton site

| N° | Outil | À quoi ça sert | Lien |
| --- | --- | --- | --- |
| 6 | **PageSpeed Insights** | Voir si ton site est lent sur téléphone | https://pagespeed.web.dev/ |
| 7 | **Screaming Frog** | Trouver les liens cassés (gratuit jusqu'à 500 adresses par analyse, sur ordinateur) | https://www.screamingfrog.co.uk/seo-spider/ |
| 8 | **Test des résultats enrichis** | Vérifier si ta page peut afficher étoiles, prix, etc. | https://search.google.com/test/rich-results |
| 9 | **Yoast SEO** | Mieux écrire tes pages WordPress (version gratuite) | https://wordpress.org/plugins/wordpress-seo/ |

## 4️⃣ Mesure

| N° | Outil | À quoi ça sert | Lien |
| --- | --- | --- | --- |
| 10 | **Google Search Console** | Les mots qui amènent des visites, et le rapport sur les réponses IA de Google | https://search.google.com/search-console |
| 11 | **Bing Webmaster Tools** | Quand Copilot et les résumés IA de Bing citent ton site (rapport « AI Performance ») | https://www.bing.com/webmasters |

## 5️⃣ Ouvre la porte à ChatGPT

Le robot de recherche de ChatGPT s'appelle **OAI-SearchBot**. Si ton site le bloque, tu n'apparais pas dans les réponses de recherche de ChatGPT (un simple lien peut quand même rester possible).

Ouvre `tonsite.com/robots.txt`.

**❌ Porte fermée :**

```text
User-agent: OAI-SearchBot
Disallow: /
```

**✅ Porte ouverte :**

```text
User-agent: OAI-SearchBot
Allow: /
```

- Garde tes autres lignes, par exemple celles qui protègent ta zone d'administration. **Ne remplace pas tout le fichier.**
- Si ton `robots.txt` contient `User-agent: *` puis `Disallow: /`, tu bloques presque tout le monde.
- Un pare-feu ou Cloudflare peut aussi bloquer ce robot, même si le fichier est correct.
- Compte environ 24 heures pour que le changement soit pris en compte.
- `GPTBot` est un autre robot : il sert à l'entraînement. Tu peux bloquer `GPTBot` et autoriser `OAI-SearchBot`.
- **Être autorisé ne garantit pas d'être cité.**

## 💸 Garde ton argent

Google le dit dans son guide du 15 mai 2026 : pour ses réponses IA, le travail reste du **référencement classique**. Pour Google, tu n'as pas besoin d'un fichier `llms.txt` ni de balises « spéciales IA ».

## 💬 Messages à copier dans Claude

Remplace ce qui est entre crochets.

**1. Ma fiche Google**

```text
Ma boutique s'appelle [nom]. Je vends [produits] à [quartier, ville]. Écris une description claire pour ma fiche Google Business Profile, puis propose la catégorie principale et 5 photos à prendre. N'invente rien : pose-moi les questions qui manquent.
```

**2. Les mots de mes clients**

```text
Voici ce que j'ai trouvé dans Google Trends, Keyword Planner, AnswerThePublic et Ubersuggest : [colle tes résultats]. Classe ces mots selon l'envie d'acheter. Dis-moi les 5 pages ou publications à faire en premier, et pourquoi.
```

**3. Réparer mon site**

```text
Voici mon rapport PageSpeed et ma liste de liens cassés : [colle ou joins]. Explique chaque problème simplement, classe-les du plus urgent au moins urgent, et donne-moi les étapes pour corriger les 3 premiers sur [WordPress ou autre].
```

**4. Vérifier mon robots.txt**

```text
Voici mon fichier robots.txt : [colle le contenu]. Dis-moi si Googlebot, Bingbot et OAI-SearchBot peuvent lire mes pages publiques. Propose la plus petite correction possible, sans ouvrir ma zone d'administration.
```

**5. Mon bilan du mois**

```text
Voici mon export Search Console de ce mois et du mois passé : [joins les fichiers]. Quels mots montent, lesquels descendent, et quelles sont les 3 actions à faire cette semaine ? Si les données ne suffisent pas, dis-le.
```

Tu peux copier ces messages dans Claude normalement. L'extension **Claude in Chrome**, qui lit et clique dans tes pages, demande un **forfait payant** et ne fonctionne pas sur téléphone.

## ✅ Par quoi commencer aujourd'hui

1. Crée ta fiche Google Business Profile.
2. Ajoute de vraies photos, tes horaires et ton numéro.
3. Demande un avis à de **vrais** clients. N'achète jamais de faux avis.
4. Si tu as un site : branche Search Console, puis vérifie ton `robots.txt`.

## 📚 Sources

- Google, fiche d'établissement : https://support.google.com/business/answer/3038063
- Google, rapport IA générative dans Search Console : https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports
- Guide de Google sur la recherche IA (analyse) : https://www.searchenginejournal.com/googles-new-ai-search-guide-calls-aeo-and-geo-still-seo/575026/
- Bing, AI Performance : https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
- OpenAI, robots : https://developers.openai.com/api/docs/bots
- Google, Keyword Planner : https://business.google.com/uk/ad-tools/keyword-planner/
- Claude in Chrome : https://support.claude.com/en/articles/12012173

---

🔔 Abonne-toi à **Avancées technologiques** pour les prochains guides.
