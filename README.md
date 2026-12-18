# TP Docker & virtualisation — WordPress + MySQL en CLI

## Niveau 1 : Novice — Étapes

**1.** Je vérifie que Docker est installé avec docker --version.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20123428.png)

**2.** Je vérifie que Docker Desktop est démarré avec docker info.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20123653.png)

**3.** Je crée le réseau dédié wordpress-net pour que les conteneurs puissent communiquer.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20123946.png)

**4.** Je vérifie que le réseau wordpress-net apparaît dans la liste.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20124221.png)

**5.** Je crée le volume mysql_data pour garder la base de données.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20124407.png)

**6.** Je crée le volume wordpress_data pour garder les fichiers du site.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20124440.png)

**7.** Je vérifie que les deux volumes existent.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20124525.png)

**8.** Je lance MySQL avec son volume et son mot de passe, Docker télécharge l'image.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20124811.png)

**9.** Le téléchargement est terminé et le conteneur MySQL est lancé.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20124846.png)

**10.** Je vérifie que le conteneur MySQL tourne avec docker ps.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20125048.png)

**11.** Je lis les logs de MySQL : il est prêt (ready for connections).

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20125114.png)

**12.** Je lance WordPress sur le même réseau, avec son volume et le port 3000, les deux conteneurs tournent.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20140116.png)

**13.** Après correction de l'erreur, la page d'installation de WordPress s'affiche.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20150156.png)

**14.** WordPress est installé.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151043.png)

**15.** Je suis connecté au tableau de bord de WordPress.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151132.png)

**16.** Je crée et publie un article.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151404.png)

**17.** J'arrête les deux conteneurs avec docker stop.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151604.png)

**18.** Je vérifie qu'ils sont arrêtés (statut Exited).

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151643.png)

**19.** Je supprime les deux conteneurs avec docker rm.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151735.png)

**20.** Je vérifie que les conteneurs ont bien été supprimés.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151754.png)

**21.** Les volumes sont toujours présents malgré la suppression des conteneurs.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20151823.png)

**22.** Je relance MySQL et WordPress avec les mêmes commandes et les mêmes volumes.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20152155.png)

**23.** L'article est toujours présent : les données ont été conservées grâce aux volumes.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20152224.png)

## Niveau 1 : Novice — Erreur rencontrée

**1.** En ouvrant localhost:3000, j'obtiens l'erreur « Error establishing a database connection ».

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20140647.png)

**2.** Je vérifie avec docker ps -a que les deux conteneurs tournent bien.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20145045.png)

**3.** Je vérifie dans les logs que MySQL est prêt.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20145222.png)

**4.** Je vérifie que les deux conteneurs sont sur le même réseau.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20145457.png)

**5.** Je compare les variables des deux conteneurs : le mot de passe de WordPress ne correspond pas à celui de MySQL. L'un est W*****3 et l'autre N*******3

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20145710.png)

**6.** Je supprime le conteneur WordPress, car on ne peut pas modifier ses variables.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20150005.png)

**7.** Je recrée le conteneur WordPress avec le bon mot de passe, ce qui corrige l'erreur.

![capture](Capture%20d%27%C3%A9cran%202026-12-16%20150111.png)

## Niveau 2 : Engineer — Étapes

**1.** Je reprends le lendemain : les anciens conteneurs sont arrêtés (Exited (255)) car ils n'avaient pas de restart policy.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20130015.png)

**2.** Je vérifie que mes volumes sont toujours là, puis je supprime les anciens conteneurs pour les recréer avec les nouvelles options.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20130335.png)

**3.** Je vérifie que le réseau wordpress-net existe toujours.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20130400.png)

**4.** Je crée un dossier de travail C:\tp-docker-niveau2 et j'entre dedans.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20130730.png)

**5.** Je crée le fichier .env qui contient les mots de passe (floutés sur la capture).

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20130945.png)

**6.** Je vérifie avec dir que le fichier s'appelle bien .env et pas .env.txt.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20131029.png)

**7.** J'écris le Dockerfile : il part de l'image wordpress:latest et ajoute un health check.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20131732.png)

**8.** Je crée le fichier Dockerfile et je l'ouvre dans le Bloc-notes.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20131745.png)

**9.** Je vérifie que les fichiers .env et Dockerfile sont bien présents.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20131749.png)

**10.** Je construis mon image wordpress-perso:1.0 avec docker build et je vérifie qu'elle apparaît dans docker images.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20131953.png)

**11.** Je relance MySQL avec --env-file .env (plus aucun mot de passe dans la commande) et --restart unless-stopped.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20132217.png)

**12.** Les logs montrent que MySQL est prêt, sans recréer la base puisqu'elle est déjà dans le volume.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20132444.png)

**13.** Je lance WordPress avec mon image, la restart policy et la limite --memory 512m : le conteneur est (healthy).

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20132837.png)

**14.** Le site fonctionne toujours et je suis encore connecté : les données ont été conservées.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20132939.png)

**15.** docker stats montre la limite de mémoire de WordPress : 142.9MiB / 512MiB.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20133434.png)

**16.** J'inspecte le réseau wordpress-net : driver bridge, sous-réseau 172.18.0.0/16, passerelle 172.18.0.1.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20133642.png)

**17.** Partie Containers de l'inspection : mysql-wp a l'IP 172.18.0.2 et wordpress-app l'IP 172.18.0.3.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20133836.png)

**18.** Les deux conteneurs sont sur le même réseau ; WordPress joint MySQL par son nom, pas par son IP.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20133901.png)

**19.** Je vérifie la restart policy de WordPress : unless-stopped.

![capture](partie2/Capture%20d%27%C3%A9cran%202026-12-18%20133925.png)

## Niveau 3 : Architect — Étapes

**1.** Je supprime les conteneurs de la partie 2, car Docker Compose va les recréer avec les mêmes noms.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20140640.png)

**2.** J'ai créé le fichier docker-compose.yml, qui décrit toute la stack : MySQL, WordPress et phpMyAdmin.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20140826.png)

**3.** Je lance toute la stack avec docker compose up -d : Compose crée le réseau, attend que MySQL soit healthy, puis démarre WordPress et phpMyAdmin. MySQL n'affiche que 3306/tcp : son port n'est pas publié sur l'hôte.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20141018.png)

**4.** WordPress fonctionne toujours sur le port 3000, sans perte de données.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20141216.png)

**5.** phpMyAdmin est accessible sur le port 8081.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20141342.png)

**6.** Page de connexion de phpMyAdmin, où je me connecte avec l'utilisateur wpuser.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20141448.png)

**7.** Dans la table wp_posts de la base wordpress, je retrouve mon article directement dans la base de données.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20141508.png)

**8.** docker port montre que WordPress est publié sur le port 3000, alors que MySQL n'a aucun port publié.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20141542.png)

**9.** docker compose down supprime les conteneurs et le réseau, les volumes restent, puis docker compose up -d recrée toute la stack.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20142230.png)

**10.** L'article est toujours présent après le down / up.

![capture](partie3/Capture%20d%27%C3%A9cran%202026-12-18%20142255.png)
