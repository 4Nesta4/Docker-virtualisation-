# TP Docker & virtualisation — WordPress + MySQL en ligne de commande

**Niveau 1 : Novice**  
**Auteur :** Nesta Meyer  
**Date :** 16 décembre 2026

## Objectif

Déployer un site WordPress relié à une base MySQL, uniquement avec des commandes
Docker dans l'invite de commandes Windows (CMD), puis prouver que les données
survivent à la suppression des conteneurs grâce aux volumes.

## Environnement

| Élément | Version |
|---|---|
| Système hôte | Windows 11, invite de commandes (CMD) |
| Docker | Docker Desktop, Docker Engine 29.10.2 (backend WSL2) |
| Image base de données | `mysql:8.0` (MySQL 8.0.46) |
| Image site web | `wordpress:latest` (WordPress 7.2) |

## Architecture

```
        Navigateur : http://localhost:3000
                     |
                     |  -p 3000:80
                     v
+-------------------------------------------------+
|            Réseau Docker : wordpress-net        |
|                                                 |
|   +------------------+     +----------------+   |
|   |  wordpress-app   | --> |   mysql-wp     |   |
|   |  port 80         |     |   port 3306    |   |
|   +------------------+     +----------------+   |
|            |                       |            |
+------------|-----------------------|------------+
             v                       v
      wordpress_data            mysql_data
   (fichiers du site)        (base de données)
```

| Type | Nom | Rôle |
|---|---|---|
| Réseau | `wordpress-net` | Permet aux conteneurs de se joindre par leur nom |
| Conteneur | `mysql-wp` | Serveur de base de données |
| Conteneur | `wordpress-app` | Serveur web et WordPress |
| Volume | `mysql_data` | Conserve la base de données |
| Volume | `wordpress_data` | Conserve les fichiers du site |

> Les mots de passe sont remplacés par `<mot_de_passe_...>` dans les commandes
> de ce README.

---

## Étape 0 — Vérifier l'environnement

```bash
docker --version
docker info
```

Ces deux commandes confirment que Docker est installé et que le moteur Docker
Desktop est bien démarré.

![docker --version](<images/Capture d’écran 2026-12-16 123428.png>)
![docker info](<images/Capture d’écran 2026-12-16 123653.png>)

---

## Étape 1 — Créer un réseau Docker dédié

```bash
docker network create wordpress-net
docker network ls
```

Sur le réseau par défaut de Docker, les conteneurs ne peuvent pas se trouver par
leur nom. Un réseau créé par l'utilisateur active un DNS interne : WordPress
pourra joindre la base en écrivant simplement `mysql-wp`.

![Création du réseau](<images/Capture d’écran 2026-12-16 123946.png>)
![Liste des réseaux](<images/Capture d’écran 2026-12-16 124221.png>)

---

## Étape 2 — Créer les volumes

```bash
docker volume create mysql_data
docker volume create wordpress_data
docker volume ls
```

Un conteneur est éphémère : tout ce qu'il écrit disparaît quand il est
supprimé. Un volume stocke les données en dehors du conteneur, ce qui permet de
les garder.

![Volume MySQL](<images/Capture d’écran 2026-12-16 124407.png>)
![Volume WordPress](<images/Capture d’écran 2026-12-16 124440.png>)
![Liste des volumes](<images/Capture d’écran 2026-12-16 124525.png>)

> Les volumes `tp3_source_data` et `tp3_target_data` visibles sur la capture
> viennent d'un autre TP. Ils n'ont aucun lien avec celui-ci.

---

## Étape 3 — Lancer MySQL

```bash
docker run -d --name mysql-wp --network wordpress-net -v mysql_data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=<mot_de_passe_root> -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wpuser -e MYSQL_PASSWORD=<mot_de_passe_wpuser> mysql:8.0
```

| Option | Rôle |
|---|---|
| `-d` | Lance le conteneur en arrière-plan |
| `--name mysql-wp` | Nom du conteneur, utilisé aussi comme nom DNS sur le réseau |
| `--network wordpress-net` | Branche le conteneur sur le réseau dédié |
| `-v mysql_data:/var/lib/mysql` | Enregistre les bases dans le volume |
| `-e MYSQL_ROOT_PASSWORD` | Mot de passe de l'administrateur MySQL (obligatoire) |
| `-e MYSQL_DATABASE` | Crée la base `wordpress` au premier démarrage |
| `-e MYSQL_USER` / `MYSQL_PASSWORD` | Crée un utilisateur dédié à WordPress |

L'image n'était pas présente sur le poste, Docker l'a donc téléchargée.

![Téléchargement de l'image MySQL](<images/Capture d’écran 2026-12-16 124811.png>)
![MySQL lancé](<images/Capture d’écran 2026-12-16 124846.png>)

Vérification que le conteneur tourne, puis lecture des journaux :

```bash
docker ps
docker logs mysql-wp
```

Les journaux montrent la création de la base `wordpress` et de l'utilisateur
`wpuser`, puis la ligne `ready for connections` : MySQL est prêt.

![docker ps](<images/Capture d’écran 2026-12-16 125048.png>)
![Journaux MySQL](<images/Capture d’écran 2026-12-16 125114.png>)

---

## Étape 4 — Lancer WordPress et le connecter à MySQL

```bash
docker run -d --name wordpress-app --network wordpress-net -p 3000:80 -v wordpress_data:/var/www/html -e WORDPRESS_DB_HOST=mysql-wp:3306 -e WORDPRESS_DB_USER=wpuser -e WORDPRESS_DB_PASSWORD=<mot_de_passe_wpuser> -e WORDPRESS_DB_NAME=wordpress wordpress:latest
```

| Option | Rôle |
|---|---|
| `-p 3000:80` | Ouvre le port 3000 du PC vers le port 80 du conteneur |
| `-v wordpress_data:/var/www/html` | Enregistre les fichiers du site dans son propre volume |
| `WORDPRESS_DB_HOST=mysql-wp:3306` | **Connexion à MySQL via le réseau**, par le nom du conteneur |

`localhost` ne fonctionnerait pas ici : pour WordPress, `localhost` désigne son
propre conteneur, où il n'y a pas de base de données.

![Les deux conteneurs actifs](<images/Capture d’écran 2026-12-16 140116.png>)

En ouvrant `http://localhost:3000`, une erreur est apparue (voir la section
[Erreurs rencontrées](#erreurs-rencontrées)). Après correction, la page
d'installation s'affiche.

---

## Étape 5 — Installer WordPress

Dans le navigateur, sur `http://localhost:3000` : choix de la langue, titre du
site, identifiant et mot de passe administrateur.

![Page d'installation](<images/Capture d’écran 2026-12-16 150156.png>)
![Installation réussie](<images/Capture d’écran 2026-12-16 151043.png>)
![Tableau de bord](<images/Capture d’écran 2026-12-16 151132.png>)

---

## Étape 6 — Créer un article

Menu **Articles → Ajouter**, puis **Publier**.

![Article publié](<images/Capture d’écran 2026-12-16 151404.png>)

---

## Étape 7 — Arrêter puis supprimer les conteneurs

```bash
docker stop wordpress-app mysql-wp
docker ps -a
```

`docker ps -a` affiche aussi les conteneurs arrêtés. Le statut `Exited (0)`
indique un arrêt normal, sans erreur.

![Arrêt des conteneurs](<images/Capture d’écran 2026-12-16 151604.png>)
![Conteneurs arrêtés](<images/Capture d’écran 2026-12-16 151643.png>)

```bash
docker rm wordpress-app mysql-wp
docker ps -a
```

Les deux conteneurs ont disparu (seul reste `hello-world`, un test antérieur).

![Suppression des conteneurs](<images/Capture d’écran 2026-12-16 151735.png>)
![Plus aucun conteneur du TP](<images/Capture d’écran 2026-12-16 151754.png>)

```bash
docker volume ls
```

**Les volumes `mysql_data` et `wordpress_data` sont toujours là.** `docker rm`
supprime le conteneur, mais pas les volumes nommés qui lui étaient attachés.

![Volumes conservés](<images/Capture d’écran 2026-12-16 151823.png>)

---

## Étape 8 — Relancer et vérifier

Les deux commandes `docker run` des étapes 3 et 4 sont relancées à
l'identique : mêmes noms, même réseau, mêmes volumes, même port.

![Relance des conteneurs](<images/Capture d’écran 2026-12-16 152155.png>)

Sur `http://localhost:3000`, aucune réinstallation n'est demandée, le compte
administrateur fonctionne et **l'article est toujours présent**.

![Article toujours présent après la relance](<images/Capture d’écran 2026-12-16 152224.png>)

Les données étaient enregistrées dans les volumes et non dans les conteneurs :
les nouveaux conteneurs les ont retrouvées.

---

## Erreurs rencontrées

### Erreur 1 — « Error establishing a database connection »

![Erreur de connexion à la base](<images/Capture d’écran 2026-12-16 140647.png>)

**Ce que l'erreur signifie :** WordPress fonctionne (c'est lui qui affiche la
page), mais il n'arrive pas à se connecter à MySQL.

**Diagnostic, de la cause la plus probable à la moins probable :**

1. Les conteneurs tournent-ils ? `docker ps -a` : les deux sont `Up`.

   ![docker ps -a](<images/Capture d’écran 2026-12-16 145045.png>)

2. MySQL est-il prêt ? `docker logs mysql-wp` : la ligne `ready for connections`
   est présente.

   ![Journaux MySQL](<images/Capture d’écran 2026-12-16 145222.png>)

3. Sont-ils sur le même réseau ? `docker network inspect wordpress-net` : les
   deux conteneurs y apparaissent (172.18.0.2 et 172.18.0.3).

   ![Inspection du réseau](<images/Capture d’écran 2026-12-16 145457.png>)

4. Les identifiants correspondent-ils ?

   ```bash
   docker inspect wordpress-app --format "{{.Config.Env}}"
   docker inspect mysql-wp --format "{{.Config.Env}}"
   ```

   ![Comparaison des variables](<images/Capture d’écran 2026-12-16 145710.png>)

**Cause :** le mot de passe donné à WordPress (`WORDPRESS_DB_PASSWORD`) n'était
pas le même que celui de l'utilisateur MySQL (`MYSQL_PASSWORD`).

| Variable | WordPress | MySQL |
|---|---|---|
| Utilisateur | `wpuser` | `wpuser` ✅ |
| Base | `wordpress` | `wordpress` ✅ |
| Hôte | `mysql-wp:3306` | `mysql-wp` ✅ |
| Mot de passe | différent | différent ❌ |

> La commande `docker run` de WordPress avec le mauvais mot de passe n'a pas été
> capturée. La capture du `docker inspect` ci-dessus montre la valeur utilisée.

**Pourquoi corriger WordPress et pas MySQL :** MySQL ne lit les variables
`MYSQL_*` qu'au premier démarrage, quand le volume est vide. L'utilisateur
`wpuser` était déjà enregistré dans `mysql_data` : modifier MySQL n'aurait rien
changé sans effacer le volume. WordPress, lui, relit ses variables à chaque
démarrage.

**Correction :** les variables d'un conteneur ne se modifient pas, il faut le
supprimer puis le recréer.

```bash
docker rm -f wordpress-app
docker run -d --name wordpress-app --network wordpress-net -p 3000:80 -v wordpress_data:/var/www/html -e WORDPRESS_DB_HOST=mysql-wp:3306 -e WORDPRESS_DB_USER=wpuser -e WORDPRESS_DB_PASSWORD=<mot_de_passe_wpuser> -e WORDPRESS_DB_NAME=wordpress wordpress:latest
```

![Suppression du conteneur](<images/Capture d’écran 2026-12-16 150005.png>)
![Recréation avec le bon mot de passe](<images/Capture d’écran 2026-12-16 150111.png>)

Après correction, la page d'installation de WordPress s'affiche.

**Leçon retenue :** les identifiants doivent être identiques des deux côtés.
Vérifier dans l'ordre conteneurs → journaux → réseau → variables permet de
trouver la cause rapidement.

---

## Conclusion

Ce TP m'a permis de comprendre trois notions de base de Docker :

- **Le réseau** : un réseau dédié permet aux conteneurs de communiquer par leur
  nom, sans connaître leurs adresses IP.
- **Les volumes** : les données sont séparées des conteneurs. On peut supprimer
  et recréer un conteneur sans rien perdre, comme le prouve l'article retrouvé
  à l'étape 8.
- **Les ports** : `-p 3000:80` rend accessible depuis le PC un service qui
  tourne isolé dans un conteneur.

J'ai aussi appris à diagnostiquer une panne avec `docker ps -a`, `docker logs`,
`docker network inspect` et `docker inspect`.
