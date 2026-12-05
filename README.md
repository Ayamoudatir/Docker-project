# Projet Docker

Cinq exercices pour utiliser les conteneurs, les images, les volumes, les réseaux et Docker Compose.

## Préparation

Installer Git, Docker et Docker Compose. Démarrer Docker Desktop sur macOS ou Windows.

```bash
git clone https://github.com/Ayamoudatir/Docker-project.git
cd Docker-project
docker --version
docker compose version
```

Exécuter les parties dans l’ordre avec les ports 8080, 5001 et 8081 disponibles.
Les commandes utilisent un terminal Bash ou Zsh.

## 1. Docker Basics et CLI

Télécharger Nginx et lancer le conteneur sur le port 8080.

```bash
docker pull nginx
docker run -d --name contenaire-docker -p 8080:80 nginx
```

![Téléchargement de Nginx](screenshots/01-docker-basics/01-pull-nginx.png)
![Démarrage de Nginx](screenshots/01-docker-basics/02-demarrage-nginx.png)

Afficher les fichiers HTML dans le conteneur.

```bash
docker exec -it contenaire-docker bash
ls /usr/share/nginx/html
exit
```

![Fichiers HTML](screenshots/01-docker-basics/03-contenu-html.png)

Ouvrir [la page Nginx](http://localhost:8080).

![Page Nginx](screenshots/01-docker-basics/04-page-nginx.png)

Comparer la configuration avant et après le redémarrage. Le port et les fichiers doivent rester identiques.

```bash
docker port contenaire-docker
docker exec contenaire-docker sh -c 'nginx -T 2>/dev/null | sha256sum'
docker restart contenaire-docker
docker port contenaire-docker
docker exec contenaire-docker sh -c 'nginx -T 2>/dev/null | sha256sum'
docker exec contenaire-docker ls /usr/share/nginx/html
curl --fail http://localhost:8080
```

Le redémarrage ne figure pas dans les captures fournies.

Supprimer le conteneur et l’image.

```bash
docker stop contenaire-docker
docker rm contenaire-docker
docker rmi nginx
```

![Suppression de Nginx](screenshots/01-docker-basics/05-suppression-conteneur-image.png)

## 2. Images et Dockerfile

Le [Dockerfile](02-dockerfile/Dockerfile) utilise Python 3.12 slim, copie les fichiers et installe Flask.
L’application [app.py](02-dockerfile/app.py) affiche Hello from Docker!.
La dépendance est définie dans [requirements.txt](02-dockerfile/requirements.txt).

Construire et lancer l’image.

```bash
docker build -t my-python-app:v1 ./02-dockerfile
docker run -d --name my-python-app -p 5001:5000 my-python-app:v1
curl --fail http://localhost:5001
```

![Construction de l’image](screenshots/02-dockerfile/01-build-image-python.png)

Ouvrir [l’application Flask](http://localhost:5001).

![Page Flask](screenshots/02-dockerfile/02-page-flask.png)

Afficher les couches de l’image.

```bash
docker history my-python-app:v1
```

![Historique de l’image](screenshots/02-dockerfile/03-historique-image.png)

## 3. Volumes et stockage

Créer le volume et démarrer MySQL 8.0.
Le mot de passe local est `root` et la base est `testdb`.

```bash
docker volume create mysql-data
docker run -d --name mysql-container \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=testdb \
  mysql:8.0
docker logs mysql-container
```

![Volume et conteneur MySQL](screenshots/03-docker-volumes/01-volume-et-demarrage-mysql.png)

Attendre que MySQL soit prêt, puis se connecter. Saisir `root` à la demande du mot de passe.

```bash
docker exec -it mysql-container mysql -u root -p
```

Créer la table et ajouter une ligne.

```sql
USE testdb;
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(100)
);
INSERT INTO users (id, name) VALUES (1, 'Aya');
SELECT * FROM users;
exit
```

![Création de la table](screenshots/03-docker-volumes/02-creation-table-users.png)

Supprimer le conteneur en conservant son volume.

```bash
docker stop mysql-container
docker rm mysql-container
```

![Suppression du conteneur](screenshots/03-docker-volumes/03-suppression-conteneur-mysql.png)

Créer un nouveau conteneur avec le même volume.

```bash
docker run -d --name mysql-container-2 \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=testdb \
  mysql:8.0
docker logs mysql-container-2
```

Attendre que MySQL soit prêt, puis vérifier les données.

```bash
docker exec -it mysql-container-2 mysql -u root -p
```

```sql
USE testdb;
SHOW TABLES;
SELECT * FROM users;
exit
```

La ligne ajoutée doit toujours être présente.
La capture montre la table conservée. Elle ne montre pas les lignes insérées.

![Table conservée après recréation](screenshots/03-docker-volumes/04-table-conservee.png)

## 4. Réseau Docker

Créer le réseau bridge et lancer Nginx avec un client Alpine.
La commande `sleep` garde le client actif.

```bash
docker network create --driver bridge internal-net
docker network ls
docker run -d --name web-server --network internal-net nginx
docker run -d --name client --network internal-net alpine sleep infinity
```

![Création du réseau](screenshots/04-docker-networking/01-creation-reseau.png)
![Démarrage des conteneurs](screenshots/04-docker-networking/02-demarrage-conteneurs.png)

Tester la communication avec le nom du conteneur.

```bash
docker exec client ping -c 4 web-server
```

![Ping par nom](screenshots/04-docker-networking/03-ping-par-nom.png)

Installer curl et demander la page Nginx.

```bash
docker exec client apk add --no-cache curl
docker exec client curl --fail http://web-server:80
```

![Requête HTTP par nom](screenshots/04-docker-networking/04-curl-par-nom.png)

## 5. Docker Compose

Le [fichier Compose complet](05-docker-compose/docker-compose.yml) lance Flask et Nginx sur un réseau commun.
Le [Dockerfile](05-docker-compose/Dockerfile) construit le backend depuis [app.py](05-docker-compose/app.py) et [requirements.txt](05-docker-compose/requirements.txt).
La [configuration Nginx](05-docker-compose/nginx.conf) transmet les requêtes au backend sur le port 5000.
Aucun fichier `.env` n’est nécessaire.

Depuis la racine du dépôt, démarrer la stack.

```bash
cd 05-docker-compose
docker compose up -d --build
```

La commande utilisée est `docker compose`, équivalent moderne de `docker-compose`.

![Démarrage de la stack](screenshots/05-docker-compose/01-demarrage-stack.png)

Ouvrir [l’application via Nginx](http://localhost:8081).

![Application via Nginx](screenshots/05-docker-compose/02-page-flask.png)

La même commande permet de reconstruire la stack.

![Reconstruction de la stack](screenshots/05-docker-compose/03-reconstruction-stack.png)
![Page après relance](screenshots/05-docker-compose/04-page-flask-apres-relance.png)

Vérifier la réponse, les journaux et l’état des services.

```bash
curl --fail http://localhost:8081
docker compose logs
docker compose ps
```

![Journaux et état des services](screenshots/05-docker-compose/05-logs-et-etat-services.png)

Arrêter la stack et revenir à la racine du dépôt.

```bash
docker compose down
cd ..
```

## Images utilisées

Les images de base proviennent des dépôts officiels Docker Hub.

| Dépôt | Tags utilisés |
| --- | --- |
| [Nginx](https://hub.docker.com/_/nginx) | `nginx:latest`, `nginx:alpine` |
| [Python](https://hub.docker.com/_/python) | `python:3.12-slim` |
| [MySQL](https://hub.docker.com/_/mysql) | `mysql:8.0` |
| [Alpine](https://hub.docker.com/_/alpine) | `alpine:latest` |

`my-python-app:v1` et l’image du backend Compose sont construites localement.
Leur utilisation ne nécessite aucun dépôt d’images personnel.

## Nettoyage des exercices

Supprimer les conteneurs des exercices et le réseau créé manuellement.

```bash
docker stop my-python-app mysql-container-2 web-server client
docker rm my-python-app mysql-container-2 web-server client
docker network rm internal-net
```

Le volume `mysql-data` reste disponible avec les données MySQL.
