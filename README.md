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



* **Manager (`YUUICHI`, 192.168.3.136) :** Gère l'état du cluster, héberge les services critiques (Traefik, Portainer).
* **Workers (`fils1`, `fils2`...) :** Exécutent les conteneurs des applications et fournissent la capacité de calcul.
* **Isolation Réseau :** Utilisation de réseaux **`overlay`** (`traefik-public`, `portainer_agent`) pour lier les conteneurs à travers les différents nœuds.

---

## ⚙️ Services & Composants Clés

| Composant | Rôle dans le Cluster | Fichier de Configuration |
| :--- | :--- | :--- |
| **Traefik (v2.x)** | Reverse Proxy intelligent et Load Balancer. Route le trafic (HTTP/HTTPS) vers les services. | `docker-compose.yml` |
| **Portainer CE** | Interface graphique pour la gestion, le déploiement, et le débogage du cluster Swarm. | `docker-compose.yml` |
| **Socket Proxy** | Sécurise l'accès de Traefik au socket Docker, limitant les permissions à la lecture seule. (Meilleure pratique en production) | `docker-compose.yml` |
| **Portainer Agent** | Déployé sur tous les Workers (`mode: global`), permet au Manager de superviser tous les nœuds. | `docker-compose.yml` |
| **WordPress Stack** | Service de démonstration simple montrant le routage via Traefik et l'utilisation des Volumes. | `wordpress-compose.yml` |

---

## 📦 Guide d'Installation & Déploiement

### Étape 1 : Initialisation du Swarm

Exécuter ces commandes **sur la machine Manager (YUUICHI)** :

```bash
# 1. Initialiser le Swarm (Utiliser l'IP locale du Manager)
docker swarm init --advertise-addr 192.168.3.136

# 2. Créer les Volumes Persistants requis
docker volume create traefik-certificates
docker volume create portainer-data

# 3. Créer les Réseaux Overlay requis par la Stack
docker network create --driver overlay --attachable traefik-public
docker network create --driver overlay portainer_agent
