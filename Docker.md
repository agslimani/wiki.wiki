# Docker - Cheat Sheet Jour 1

## Concepts fondamentaux

### Image

Une image est un modèle permettant de créer un conteneur.

Analogie Java :

```java
class Client {
}
```

Docker :

```text
Image Docker
```

Lister les images :

```bash
docker images
```

---

### Container

Un conteneur est une instance créée à partir d'une image.

Analogie Java :

```java
Client client = new Client();
```

Docker :

```text
Container Docker
```

Lister les conteneurs actifs :

```bash
docker ps
```

Lister tous les conteneurs :

```bash
docker ps -a
```

---

## Cycle de vie

```text
Image
  |
docker run
  |
  v
Container Running
  |
docker stop
  |
  v
Container Exited
  |
docker start
  |
  v
Container Running
  |
docker rm
  |
  v
Container supprimé
```

---

## Commandes de base

### Vérifier la version Docker

```bash
docker --version
```

---

### Afficher les images

```bash
docker images
```

---

### Afficher les conteneurs actifs

```bash
docker ps
```

---

### Afficher tous les conteneurs

```bash
docker ps -a
```

---

### Télécharger et exécuter une image

```bash
docker run hello-world
```

Docker :

1. Télécharge l'image
2. Crée un conteneur
3. Démarre le conteneur

---

### Exécuter Nginx

```bash
docker run -d -p 8080:80 nginx
```

Signification :

```text
-d           : exécution en arrière-plan
-p 8080:80   : port PC -> port container
```

Schéma :

```text
localhost:8080
      |
      v
container:80
```

---

### Arrêter un conteneur

```bash
docker stop <container_id>
```

Exemple :

```bash
docker stop 705ccc6715ca
```

---

### Démarrer un conteneur arrêté

```bash
docker start <container_id>
```

Exemple :

```bash
docker start 705ccc6715ca
```

---

### Afficher les logs

```bash
docker logs <container_id>
```

Exemple :

```bash
docker logs 705ccc6715ca
```

---

### Afficher les informations détaillées

```bash
docker inspect <container_id>
```

Exemple :

```bash
docker inspect 705ccc6715ca
```

---

### Supprimer un conteneur

```bash
docker rm <container_id>
```

Exemple :

```bash
docker rm 705ccc6715ca
```

---

### Supprimer une image

```bash
docker rmi <image>
```

Exemple :

```bash
docker rmi nginx
```

---

## Notions importantes

### docker run

```text
docker run = docker create + docker start
```

---

### Image vs Container

```text
Image = Classe Java

Container = Objet Java
```

Exemple :

```java
Client c1 = new Client();
Client c2 = new Client();
Client c3 = new Client();
```

Docker :

```bash
docker run nginx
docker run nginx
docker run nginx
```

Résultat :

```text
1 image nginx
3 containers nginx
```

---

### Où sont stockées les images ?

Les images téléchargées sont stockées localement sur le poste.

Afficher les images présentes :

```bash
docker images
```

---

## Commandes apprises aujourd'hui

```bash
docker --version

docker images

docker ps

docker ps -a

docker run hello-world

docker run -d -p 8080:80 nginx

docker logs <container_id>

docker stop <container_id>

docker start <container_id>

docker inspect <container_id>

docker rm <container_id>

docker rmi <image>
```

---

## Prochaine étape

Dockeriser une application Spring Boot :

```bash
mvn clean package

docker build -t hello-api .

docker run -p 8080:8080 hello-api
```

Concepts à découvrir :

- Dockerfile
- docker build
- Image personnalisée
- Container Spring Boot
- Docker Compose
