# BOUCLIER : ferme ton serveur aux robots, pas à pas

Un guide offert par la page **Avancées Technologiques** (@avanceestechnologiques), par Mardochée Mulango, MARILTECH.

Tu as commenté **BOUCLIER** ? Dès qu'un serveur (VPS) est en ligne, des robots scannent Internet en permanence et testent ses portes : mots de passe faciles (`admin:admin`, `root`, `guest`), ports oubliés, fichiers `.env` laissés en public. Ce guide te montre comment fermer ces portes en 4 étapes, sur un serveur **Ubuntu** (22.04 ou 24.04).

> **Règle d'or :** garde toujours **une session SSH ouverte** pendant que tu fais ces réglages. Si tu te trompes, tu peux encore corriger. Teste chaque changement dans une **deuxième** fenêtre avant de fermer la première.

---

## Sommaire

1. [Voir ce qui est ouvert](#1-voir-ce-qui-est-ouvert)
2. [Le pare-feu UFW, dans le bon ordre](#2-le-pare-feu-ufw-dans-le-bon-ordre)
3. [La connexion par clé SSH (et plus de mot de passe)](#3-la-connexion-par-clé-ssh-et-plus-de-mot-de-passe)
4. [Le fichier .env hors du dossier public](#4-le-fichier-env-hors-du-dossier-public)
5. [Le piège Docker : il passe à côté d'UFW](#5-le-piège-docker--il-passe-à-côté-dufw)
6. [Bonus : les protections en plus](#6-bonus--les-protections-en-plus)
7. [La checklist finale](#7-la-checklist-finale)

---

## 1. Voir ce qui est ouvert

Avant de fermer, regarde ce qui écoute sur ton serveur :

```bash
sudo ss -tulpn
```

Chaque ligne avec `0.0.0.0:PORT` ou `[::]:PORT` est **ouverte sur Internet**. Une ligne avec `127.0.0.1:PORT` n'est accessible que depuis le serveur lui-même (c'est ce qu'on veut pour une base de données).

Depuis **un autre ordinateur**, tu peux vérifier ce qu'un robot voit :

```bash
nmap -Pn TON_ADRESSE_IP
```

---

## 2. Le pare-feu UFW, dans le bon ordre

L'ordre est crucial : si tu actives le pare-feu **avant** d'autoriser SSH, tu te coupes toi-même l'accès.

```bash
# 1. Par défaut : tout ce qui entre est refusé, tout ce qui sort est autorisé
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. AVANT d'activer : autorise SSH, sinon tu te bloques dehors
sudo ufw allow OpenSSH

# 3. Ouvre seulement ce dont tu as besoin (ici, un site web)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 4. Maintenant seulement, active le pare-feu
sudo ufw enable

# 5. Vérifie
sudo ufw status verbose
```

Ne fais **jamais** `sudo ufw allow` sur le port de ta base de données (3306, 5432, 6379, 27017…) : elle ne doit pas être visible depuis Internet.

Le résultat : les ports fermés **ne répondent plus**. Pour un robot, ton serveur devient presque invisible.

---

## 3. La connexion par clé SSH (et plus de mot de passe)

Les robots testent des milliers de mots de passe. Avec une **clé SSH**, il n'y a plus de mot de passe à deviner.

### Étape A : crée ta clé (sur TON ordinateur, pas sur le serveur)

```bash
ssh-keygen -t ed25519 -C "ton-email@exemple.com"
```

Appuie sur Entrée pour l'emplacement par défaut, et choisis une **phrase de passe** pour protéger la clé.

### Étape B : envoie la clé sur le serveur

```bash
ssh-copy-id utilisateur@TON_ADRESSE_IP
```

Sur Windows (PowerShell), si `ssh-copy-id` n'existe pas :

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh utilisateur@TON_ADRESSE_IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

### Étape C : teste la connexion par clé

Ouvre une **nouvelle** fenêtre et connecte-toi :

```bash
ssh utilisateur@TON_ADRESSE_IP
```

Si tu entres **sans taper le mot de passe du serveur**, la clé fonctionne. Sinon, **arrête-toi là** et corrige avant de continuer.

### Étape D : désactive les mots de passe

Sur le serveur :

```bash
sudo nano /etc/ssh/sshd_config
```

Mets (ou modifie) ces lignes :

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

Attention : sur Ubuntu, un fichier dans `/etc/ssh/sshd_config.d/` peut **réactiver** les mots de passe. Vérifie :

```bash
grep -ri passwordauthentication /etc/ssh/sshd_config.d/
```

Si une ligne dit `PasswordAuthentication yes`, remplace-la par `no`.

Vérifie la configuration, puis redémarre SSH :

```bash
sudo sshd -t && sudo systemctl restart ssh
```

Teste encore une fois dans une **nouvelle** fenêtre avant de fermer l'ancienne.

> `PermitRootLogin no` suppose que tu as un utilisateur normal avec `sudo`. Si tu te connectes uniquement en `root`, crée d'abord un utilisateur (`sudo adduser mulango` puis `sudo usermod -aG sudo mulango`) et copie-lui ta clé.

---

## 4. Le fichier .env hors du dossier public

Le fichier `.env` contient tes mots de passe de base de données et tes clés d'API. Des robots demandent `https://ton-site.com/.env` à des millions de sites. S'il est dans le dossier public, **ils le téléchargent**.

| Dossier | Visible sur Internet ? | Ce qu'on y met |
|---|---|---|
| `/var/www/html` (public) | Oui | Seulement les fichiers du site (HTML, images, `index.php`) |
| `/home/app` (privé) | Non | Le code de l'application, le `.env` |

À faire :

```bash
# déplace le .env hors du dossier public
sudo mv /var/www/html/.env /home/app/.env

# seul le propriétaire peut le lire
chmod 600 /home/app/.env
```

Teste depuis ton téléphone ou un autre ordinateur :

```bash
curl -I https://ton-site.com/.env
```

La réponse doit être **404** ou **403**, jamais **200**.

Pour Nginx, tu peux aussi bloquer tous les fichiers cachés :

```nginx
location ~ /\.(?!well-known) {
    deny all;
}
```

---

## 5. Le piège Docker : il passe à côté d'UFW

**Attention :** quand tu publies un port avec Docker (`-p 5432:5432` ou `ports:` dans `docker-compose.yml`), Docker modifie lui-même les règles réseau du serveur. Le port devient accessible depuis Internet **même si UFW le bloque**. C'est expliqué dans la documentation officielle de Docker.

### La solution : publie les ports seulement en local

Dans `docker-compose.yml`, remplace :

```yaml
ports:
  - "5432:5432"
```

par :

```yaml
ports:
  - "127.0.0.1:5432:5432"
```

Le port n'est alors accessible que depuis le serveur lui-même. Pour une base de données utilisée uniquement par tes autres conteneurs, **ne publie aucun port** : les conteneurs se parlent par leur réseau Docker interne.

Seul ton reverse proxy (Nginx, Caddy, Traefik) doit publier les ports 80 et 443.

Vérifie ensuite :

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Tout ce qui affiche `0.0.0.0:` est ouvert sur Internet.

---

## 6. Bonus : les protections en plus

**Bloquer les robots qui insistent (Fail2ban)**

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

Une adresse qui rate plusieurs connexions SSH est bannie automatiquement.

**Installer les mises à jour de sécurité automatiquement**

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

**Voir qui frappe à ta porte**

```bash
sudo journalctl -u ssh --since "1 hour ago" | grep -i "invalid user"
```

Tu verras les tentatives des robots avec `root`, `admin`, `test`, `ubuntu`… La preuve que ces réglages servent.

---

## 7. La checklist finale

- [ ] `sudo ufw status` affiche **active**, avec seulement SSH, 80 et 443
- [ ] Connexion par **clé SSH** testée et fonctionnelle
- [ ] `PasswordAuthentication no` et `PermitRootLogin no` actifs
- [ ] Aucun `PasswordAuthentication yes` dans `/etc/ssh/sshd_config.d/`
- [ ] `.env` **hors** du dossier public, avec les droits `600`
- [ ] `curl -I https://ton-site.com/.env` renvoie **404** ou **403**
- [ ] Ports Docker des bases de données en `127.0.0.1:` ou non publiés
- [ ] `nmap` depuis un autre ordinateur ne montre que 22, 80 et 443
- [ ] Fail2ban et mises à jour automatiques installés

---

**Ce guide t'a aidé ?** Abonne-toi à **Avancées Technologiques** sur Facebook pour plus de guides tech et cybersécurité chaque semaine, et partage ce lien à un ami développeur.
