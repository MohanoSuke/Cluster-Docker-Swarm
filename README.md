# 🐳 Infrastructure Docker Swarm & Reverse Proxy Traefik

Projet de mise en place d'une infrastructure conteneurisée à haute disponibilité (HA) basée sur **Docker Swarm**, gérée par **Portainer**, et routée par un **Reverse Proxy dynamique (Traefik)**.

## 🎯 Objectif du Projet

Ce projet visait à simuler un environnement de production en conteneurs, axé sur la gestion centralisée et la résilience, en mettant en œuvre les éléments suivants :

* **Cluster Swarm HA :** Création et configuration d'un cluster composé d'un nœud Manager et de Workers.
* **Reverse Proxy Dynamique :** Déploiement de **Traefik** pour acheminer automatiquement le trafic HTTP vers les services (Portainer, WordPress) via des noms de domaine (ex: `portainer.localhost`).
* **Gestion Visuelle :** Utilisation de **Portainer** pour gérer l'ensemble des services, des stacks et des nœuds sans utiliser la ligne de commande.
* **Sécurité :** Mise en place d'un **Socket Proxy** pour sécuriser l'accès de Traefik au moteur Docker sur le Manager.
* **Réseau Overlay :** Configuration des réseaux permettant la communication entre les conteneurs répartis sur différents nœuds (Manager/Worker).

---

## 🧱 Architecture Mise en Place

Le système est basé sur trois machines virtuelles et utilise les capacités de réplication et de basculement automatique de Docker Swarm.



* **Manager :** Gère l'état du cluster, héberge les services critiques (Traefik, Portainer).
* **Workers :** Exécutent les conteneurs des applications et fournissent la capacité de calcul.
* **Isolation Réseau :** Utilisation de réseaux **`overlay`** (`traefik-public`, `portainer_agent`) pour lier les conteneurs à travers les différents nœuds.

---

## ⚙️ Services & Composants Clés

| Composant | Rôle dans le Cluster | Fichier de Configuration |
| :--- | :--- | :--- |
| **Traefik** | Reverse Proxy intelligent et Load Balancer. Route le trafic (HTTP/HTTPS) vers les services. | `docker-compose.yml` |
| **Portainer CE** | Interface graphique pour la gestion, le déploiement, et le débogage du cluster Swarm. | `docker-compose.yml` |
| **Socket Proxy** | Sécurise l'accès de Traefik au socket Docker sur le Manager, limitant les permissions à la lecture seule. | `docker-compose.yml` |
| **Portainer Agent** | Déployé en mode `global` sur tous les Workers, il permet au Manager de superviser tous les nœuds du Swarm. | `docker-compose.yml` |
| **WordPress Stack** | Service d'application complet (Web + DB) de démonstration, routé par Traefik. | `wordpress-compose.yml` |
| **Whoami** | Application de test ultra-légère. Utilisée pour vérifier la connectivité et le routage correct de Traefik. | `whoami-compose.yml` |
| **Nginx** | Serveur Web léger et statique. Sert d'exemple simple de service applicatif routé. | `nginx-compose.yml` |

---

## 📦 Guide d'Installation & Déploiement

Avant tout il faut que vos machines se ping entre elles !

### Étape 1 : Initialisation du Swarm

Exécuter ces commandes **sur la machine Master** :

```bash
# 1. Initialiser le Swarm (Utiliser l'IP locale du Manager)
docker swarm init --advertise-addr (Votre IP)

# 2. Créer les Volumes Persistants requis
docker volume create traefik-certificates
docker volume create portainer-data

# 3. Créer les Réseaux Overlay requis par la Stack
docker network create --driver overlay --attachable traefik-public
docker network create --driver overlay portainer_agent
````
### Étape 2 : Configuration Inter-Nœuds ( /etc/hosts )

Pour garantir que les machines puissent communiquer entre elles par nom (Manager vers Workers, et vice-versa), modifiez le fichier /etc/hosts sur tous les nœuds du cluster (Manager et Workers).

```bash
# Exemple de contenu à ajouter à /etc/hosts sur CHAQUE machine (Manager, Worker 1, Worker 2...)

<MANAGER_IP>    <NOM_DU_MANAGER>
<WORKER1_IP>    <NOM_DU_WORKER_1>
<WORKER2_IP>    <NOM_DU_WORKER_2>

# Exemple concret :
# 192.168.1.10  Manager
# 192.168.1.11  Worker1
# 192.168.1.12  Worker2
```
### Étape 3 : Jointure des Workers

Exécuter cette commande sur chaque machine Worker pour les ajouter au cluster :
Le token de jointure est récupéré lors de la création du Manager.

```Bash
# Sur le MANAGER, récupérer le jeton le plus récent avec :
docker swarm join-token worker
# Sur le WORKER, exécuter la commande de jointure :
sudo docker swarm join --token <TOKEN_DE_JOINTURE> <MANAGER_IP>:2377
```
### Étape 4 : Déploiement des Stacks

Exécuter ces commandes sur le Manager depuis le répertoire du projet (~/swarm) :

```Bash
# 1. Déploiement de l'infrastructure (Traefik, Portainer, Socket Proxy)
docker stack deploy -c docker-compose.yml infra

# 2. Déploiement des services applicatifs
docker stack deploy -c wordpress-compose.yml wordpress
docker stack deploy -c whoami-compose.yml whoami
docker stack deploy -c nginx-compose.yml nginx
```
---

## 📁 Structure du Projet
```bash
swarm/
├── docker-compose.yml          # Stack Infra (Traefik, Portainer, Socket Proxy)
├── wordpress-compose.yml       # Stack Applicative (WordPress)
├── whoami-compose.yml          # Stack Applicative (Whoami)
└── nginx-compose.yml           # Stack Applicative (Nginx)
```
