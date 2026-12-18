# TP Docker : WordPress + MySQL

Déploiement d'un WordPress connecté à MySQL avec Docker, en trois niveaux : en ligne de commande (Novice), avec Dockerfile, health check et `.env` (Engineer), puis avec Docker Compose et phpMyAdmin (Architect).

- **Système** : Kali Linux
- **Auteur** : Guilhem Font
- **Date** : 18/12/2026

> Les mots de passe utilisés ici sont des mots de passe de test, sans aucune valeur.

## Sommaire

1. [Préparation de l'environnement](#0-préparation-de-lenvironnement)
2. [Niveau 1 : Novice](#niveau-1--novice)
3. [Niveau 2 : Engineer](#niveau-2--engineer)
4. [Niveau 3 : Architect](#niveau-3--architect)
5. [Erreurs rencontrées](#erreurs-rencontrées)
6. [Structure du dépôt](#structure-du-dépôt)

---

## 0. Préparation de l'environnement

### Installation de Docker

```bash
sudo apt update
sudo apt install -y docker.io docker-compose curl git
```

Installe le moteur Docker, docker-compose, curl et git.



### Démarrage de Docker et droits utilisateur

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

Démarre Docker, l'active au boot, puis ajoute mon utilisateur au groupe `docker` pour ne plus avoir besoin de `sudo`.



### Test

```bash
docker run hello-world
```

Vérifie que Docker fonctionne.



---

## Niveau 1 : Novice

### 1. Créer un réseau Docker dédié

```bash
docker network create wp-net
```

Crée un réseau privé sur lequel les conteneurs se joignent par leur nom.



### 2. Créer les volumes

```bash
docker volume create db_data
docker volume create wp_data
```

Crée un volume pour MySQL et un pour WordPress. Ils conservent les données même si les conteneurs sont supprimés.



### 3. Lancer MySQL

```bash
docker run -d --name db --network wp-net \
  -v db_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=RootPass123 \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=WpPass123 \
  mysql:8.4
```

| Option | Rôle |
|---|---|
| `-d` | Exécution en arrière-plan |
| `--name db` | Nom du conteneur, utilisé par WordPress pour se connecter |
| `--network wp-net` | Rattache le conteneur au réseau dédié |
| `-v db_data:/var/lib/mysql` | Stocke les données dans le volume |
| `-e ...` | Mot de passe root, base de données, utilisateur et mot de passe |



Vérification que MySQL est prêt :

```bash
docker logs db | tail -5
```



### 4. Lancer WordPress et le connecter à MySQL

```bash
docker run -d --name wordpress --network wp-net \
  -p 3000:80 \
  -v wp_data:/var/www/html \
  -e WORDPRESS_DB_HOST=db:3306 \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=WpPass123 \
  wordpress:latest
```

- `-p 3000:80` : le port 3000 de l'hôte est redirigé vers le port 80 du conteneur.
- `WORDPRESS_DB_HOST=db:3306` : WordPress joint MySQL via le réseau Docker grâce au nom `db`.


```bash
docker ps
```



### 5. Installer WordPress

Ouverture de `http://localhost:3000`, choix de la langue, puis saisie du titre du site, de l'identifiant et du mot de passe administrateur.



### 6. Créer un article

Dans l'administration : **Articles → Ajouter**, puis **Publier**.



### 7. Arrêter puis supprimer les conteneurs

```bash
docker stop wordpress db
docker rm wordpress db
docker ps -a
docker volume ls
```

Les conteneurs sont supprimés mais les volumes `db_data` et `wp_data` existent toujours.



### 8. Relancer et vérifier la persistance

Relance des commandes des étapes 3 et 4 (identiques). L'article est toujours présent et WordPress n'a pas redemandé l'installation.



---

## Niveau 2 : Engineer

Suppression des conteneurs du niveau 1 (les volumes et le réseau sont conservés) :

```bash
docker rm -f wordpress db
```

### 1. Mots de passe dans un fichier `.env`

Fichier `.env` (non publié, voir `.env.example`) :

```
MYSQL_ROOT_PASSWORD=RootPass123
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=WpPass123
WORDPRESS_DB_HOST=db:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=WpPass123
```

Les mots de passe ne sont plus écrits dans les commandes.



### 2. Dockerfile basé sur l'image WordPress, avec Health Check

```dockerfile
FROM wordpress:latest
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -f http://localhost/wp-login.php || exit 1
```

Toutes les 30 secondes, Docker teste que la page de connexion répond. Sinon le conteneur passe en `unhealthy`.

```bash
docker build -t mon-wordpress .
```



### 3. Relancer avec `.env`, restart policy et limite mémoire

```bash
docker run -d --name db --network wp-net --env-file .env \
  --restart unless-stopped \
  -v db_data:/var/lib/mysql \
  mysql:8.4

docker run -d --name wordpress --network wp-net --env-file .env \
  --restart unless-stopped \
  --memory=512m \
  -p 3000:80 \
  -v wp_data:/var/www/html \
  mon-wordpress
```

- `--env-file .env` : charge les variables depuis le fichier.
- `--restart unless-stopped` : redémarrage automatique, sauf arrêt manuel.
- `--memory=512m` : limite WordPress à 512 Mo de RAM.


### 4. Vérifications

**Statut du conteneur (health check)**

```bash
docker ps
```



**Limite mémoire**

```bash
docker stats --no-stream
```



**Restart policy**

```bash
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' wordpress
```



**Inspection du réseau**

```bash
docker network inspect wp-net
```

Les conteneurs `db` et `wordpress` apparaissent dans la section `Containers`.



---

## Niveau 3 : Architect

Suppression des conteneurs précédents pour libérer le port 3000 :

```bash
docker rm -f wordpress db
```

### 1. Description de la stack dans `docker-compose.yml`


- `db` : MySQL 8.4, **sans publication de port sur l'hôte** (pas de section `ports:`), avec healthcheck.
- `wordpress` : construit depuis le Dockerfile, port 3000, limite mémoire de 512 Mo, démarre une fois MySQL en bonne santé.
- `phpmyadmin` : interface d'administration de la base, sur le port **8081**.
- Deux volumes (`db_data`, `wp_data`) et un réseau (`wpnet`).



### 2. Lancer la stack

```bash
docker compose up -d --build
docker compose ps
```



### 3. Tests

- WordPress : `http://localhost:3000` (nouveaux volumes, donc nouvelle installation).
- phpMyAdmin : `http://localhost:8081` (utilisateur `wpuser`).
- MySQL non exposé sur l'hôte :

```bash
sudo ss -tlnp | grep 3306
```

Aucune sortie : le port 3306 n'est pas publié.



### 4. Arrêter la stack

```bash
docker compose down
```

Sans l'option `-v`, les volumes sont conservés. Après un nouveau `docker compose up -d`, l'article est toujours présent.


---

## Erreurs rencontrées



### Erreur 1 : arrêt des conteneurs avant l'installation de WordPress

- **Ce qui s'est passé** : j'ai lancé `docker stop wordpress db` par erreur avant l'étape d'installation de WordPress.
- **Cause** : mauvaise manipulation, commande de l'étape 7 lancée trop tôt.
- **Correction** : `docker stop` arrête sans supprimer, donc il suffit de redémarrer.

```bash
docker start db
# attendre 30 secondes
docker start wordpress
```


### Erreur 2 : `permission denied ... docker.sock`

- **Message** : `permission denied while trying to connect to the Docker daemon socket`
- **Cause** : mon utilisateur n'était pas dans le groupe `docker`.
- **Correction** :

```bash
sudo usermod -aG docker $USER
newgrp docker
```


### Erreur 3 : `port is already allocated`

- **Message** : `Bind for 0.0.0.0:3000 failed: port is already allocated`
- **Cause** : un ancien conteneur utilisait déjà le port 3000.
- **Correction** :

```bash
sudo ss -tlnp | grep 3000
docker rm -f wordpress
```



### Erreur 4 : `Error establishing a database connection`

- **Cause** : MySQL n'avait pas fini de démarrer, ou les identifiants différaient entre MySQL et WordPress.
- **Correction** : attendre, vérifier `docker logs db`, vérifier la cohérence du `.env`.



---

## Structure du dépôt

```
tp-wordpress/
├── README.md
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
└── screenshots/
```

Le fichier `.env` contient les mots de passe et est exclu du dépôt via `.gitignore`. Pour reproduire le TP : copier `.env.example` en `.env` et remplacer `change_me` par des mots de passe.
