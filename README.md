# TP Docker & virtualisation — WordPress + MySQL en CLI

## Étapes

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

## Erreur rencontrée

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
