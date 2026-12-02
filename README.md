# 🚌 Gestion de Transports Publics

Application web de gestion d'un réseau de transports publics (lignes, stations et horaires) construite selon une **architecture microservices** avec **Spring Boot / Spring Cloud**, **React (Vite)**, **MySQL** et **Docker Compose**.

---

## 📑 Sommaire

- [Architecture](#-architecture)
- [Stack technique](#-stack-technique)
- [Structure du projet](#-structure-du-projet)
- [Microservices & Modèles de données](#-microservices--modèles-de-données)
- [Endpoints API](#-endpoints-api)
- [Démarrage avec Docker (recommandé)](#-démarrage-avec-docker-recommandé)
- [Démarrage en local (hors Docker)](#-démarrage-en-local-hors-docker)
- [Configuration et ports](#-configuration-et-ports)
- [Points d'attention techniques](#-points-dattention-techniques)

---

## 🏗️ Architecture

Le système repose sur le pattern **Database-per-Service**, un registre de services **Netflix Eureka**, une passerelle réactive **Spring Cloud Gateway** et une communication synchrone inter-services via **OpenFeign**.

```mermaid
flowchart LR
    User["🌐 Navigateur"] -->|"HTTP :80"| Nginx["Frontend React + Nginx"]
    Nginx -->|"/api/*"| GW["API Gateway (:8080)"]

    GW -->|"/api/lignes/** (StripPrefix=1)"| SL["ServiceLignes (:8081)"]
    GW -->|"/api/stations/** (StripPrefix=1)"| SS["ServiceStations (:8082)"]
    GW -->|"/api/horaires/** (StripPrefix=1)"| SH["ServiceHoraires (:8083)"]

    SL <-->|"OpenFeign (suppression cascade)"| SS
    SL <-->|"OpenFeign (suppression cascade)"| SH
    SS -->|"OpenFeign (GET /lignes/{id})"| SL
    SH -->|"OpenFeign (GET /lignes/{id})"| SL

    SL --> DBL[("MySQL lignes_db\n(:3307 -> 3306)")]
    SS --> DBS[("MySQL stations_db\n(:3308 -> 3306)")]
    SH --> DBH[("MySQL horaires_db\n(:3309 -> 3306)")]

    SL -.->|"Enregistrement"| Eureka["Eureka Server (:8761)"]
    SS -.->|"Enregistrement"| Eureka
    SH -.->|"Enregistrement"| Eureka
    GW -.->|"Enregistrement"| Eureka
```

### Flux inter-services (OpenFeign)
- **Enrichissement des données** : `ServiceStations` et `ServiceHoraires` interrogent `ServiceLignes` (`GET /lignes/{id}`) afin d'inclure le champ `nomLigne` dans leurs réponses (`StationRespDto`, `HoraireRespDto`). En cas d'indisponibilité de `ServiceLignes`, `nomLigne` prend la valeur `"Inconnue"`.
- **Suppression en cascade** : Lors de la suppression d'une ligne (`DELETE /lignes/{id}`), `ServiceLignes` appelle `ServiceStations` (`DELETE /stations/ligne/{ligneId}`) et `ServiceHoraires` (`DELETE /horaires/ligne/{ligneId}`) avant de supprimer la ligne en base.

---

## 🛠️ Stack technique

### Backend
- **Java** : 17
- **Spring Boot** : `3.4.1` (`api-gateway`, `ServiceLignes`, `ServiceStations`, `ServiceHoraires`) et `4.0.1` (`eureka-server`)
- **Spring Cloud** : `2024.0.0` (services & gateway) et `2025.1.0` (`eureka-server`)
- **Modules Spring** : Spring Web, Spring WebFlux + Spring Cloud Gateway, Spring Data JPA, OpenFeign, Netflix Eureka Server & Client
- **Base de données** : MySQL `8.0` (`mysql-connector-j`)
- **Outils** : Maven (Maven Wrapper `mvnw` inclus), Lombok

### Frontend
- **React** : `19.2.0`
- **Vite** : `7.2.4` (avec `babel-plugin-react-compiler`)
- **Routage** : `react-router-dom` `7.1.1`
- **Client HTTP** : `axios` `1.7.9`
- **Serveur de production** : Nginx (`nginx:alpine`) avec proxy inverse `/api/` vers `api-gateway:8080`

### Infrastructure
- **Docker** & **Docker Compose** (builds multi-stage Maven/Temurin 17 et Node 20/Nginx)

---

## 📁 Structure du projet

```text
Gestion-de-transports-publics/
├── api-gateway/                # Passerelle API Spring Cloud Gateway (:8080)
├── eureka-server/              # Serveur de découverte Netflix Eureka (:8761)
├── ServiceLignes/              # Microservice CRUD des lignes (:8081)
├── ServiceStations/            # Microservice CRUD des stations (:8082)
├── ServiceHoraires/            # Microservice CRUD des horaires (:8083)
├── frontend/                   # Interface web React + Vite + Nginx (:80)
│   ├── src/
│   │   ├── pages/              # Pages Lignes, Stations, Horaires
│   │   └── services/api.js     # Client Axios (/api)
│   ├── Dockerfile
│   └── nginx.conf
├── docker-compose.yml          # Orchestration complète (3 MySQL + 5 services + frontend)
├── DOCKER-README.md            # Guide détaillé des commandes Docker
└── README.md                   # Documentation générale du projet
```

Chaque microservice métier (`ServiceLignes`, `ServiceStations`, `ServiceHoraires`) suit une architecture en couches homogène :
- `entities/` : Entités JPA
- `dto/` : Objets de requête (`*ReqDto`) et de réponse (`*RespDto`)
- `mappers/` : Conversion Entité ↔ DTO
- `repositories/` : Interfaces `JpaRepository`
- `clients/` : Clients `@FeignClient`
- `services/` : Logique métier (`*Service`, `*ServiceImpl`)
- `web/` : Contrôleurs REST (`*Controller`)

---

## 🗄️ Microservices & Modèles de données

| Service | Base MySQL | Table | Champs |
| :--- | :--- | :--- | :--- |
| **ServiceLignes** | `lignes_db` | `lignes` | `id` (PK), `nom` (`String`), `type` (`String`, ex. Bus, Tram) |
| **ServiceStations** | `stations_db` | `stations` | `id` (PK), `nom` (`String`), `adresse` (`String`), `ligne_id` (`Long`) |
| **ServiceHoraires** | `horaires_db` | `horaires` | `id` (PK), `ligne_id` (`Long`), `heure_depart` (`LocalTime`), `heure_arrivee` (`LocalTime`) |

---

## 🔌 Endpoints API

Toutes les requêtes client passent par l'**API Gateway** (`http://localhost:8080`) sous le préfixe `/api` (le filtre `StripPrefix=1` retire `/api` avant de transmettre au microservice cible).

### Lignes (`/api/lignes`)
| Méthode | Endpoint Gateway | Description |
| :--- | :--- | :--- |
| `GET` | `/api/lignes` | Récupérer toutes les lignes |
| `GET` | `/api/lignes/{id}` | Récupérer une ligne par son ID |
| `POST` | `/api/lignes` | Créer une ligne (`{ "nom", "type" }`) |
| `PUT` | `/api/lignes/{id}` | Mettre à jour une ligne |
| `DELETE` | `/api/lignes/{id}` | Supprimer une ligne (+ stations et horaires associés) |

### Stations (`/api/stations`)
| Méthode | Endpoint Gateway | Description |
| :--- | :--- | :--- |
| `GET` | `/api/stations` | Récupérer toutes les stations (avec `nomLigne`) |
| `GET` | `/api/stations/{id}` | Récupérer une station par son ID |
| `GET` | `/api/stations/ligne/{ligneId}` | Récupérer les stations d'une ligne |
| `POST` | `/api/stations` | Créer une station (`{ "nom", "adresse", "ligneId" }`) |
| `PUT` | `/api/stations/{id}` | Mettre à jour une station |
| `DELETE` | `/api/stations/{id}` | Supprimer une station |
| `DELETE` | `/api/stations/ligne/{ligneId}` | Supprimer toutes les stations d'une ligne |

### Horaires (`/api/horaires`)
| Méthode | Endpoint Gateway | Description |
| :--- | :--- | :--- |
| `GET` | `/api/horaires` | Récupérer tous les horaires (avec `nomLigne`) |
| `GET` | `/api/horaires/{id}` | Récupérer un horaire par son ID |
| `GET` | `/api/horaires/ligne/{ligneId}` | Récupérer les horaires d'une ligne |
| `POST` | `/api/horaires` | Créer un horaire (`{ "ligneId", "heureDepart", "heureArrivee" }`) |
| `PUT` | `/api/horaires/{id}` | Mettre à jour un horaire |
| `DELETE` | `/api/horaires/{id}` | Supprimer un horaire |
| `DELETE` | `/api/horaires/ligne/{ligneId}` | Supprimer tous les horaires d'une ligne |

---

## 🐳 Démarrage avec Docker (recommandé)

### Prérequis
- Docker Desktop & Docker Compose
- Au moins **4 Go de RAM** disponibles

### Lancement

```bash
# Construire et démarrer l'ensemble de la stack
docker-compose up --build

# Ou en arrière-plan
docker-compose up -d --build
```

Pour plus de commandes (logs, redémarrage ciblé, nettoyage des volumes), consulter [DOCKER-README.md](./DOCKER-README.md).

### URLs d'accès (Docker)
- **Interface Web (Frontend)** : http://localhost
- **API Gateway** : http://localhost:8080
- **Eureka Dashboard** : http://localhost:8761
- **ServiceLignes** : http://localhost:8081
- **ServiceStations** : http://localhost:8082
- **ServiceHoraires** : http://localhost:8083

---

## 💻 Démarrage en local (hors Docker)

### Prérequis
- **JDK 17**
- **Maven** (ou `./mvnw` / `mvnw.cmd` fourni dans chaque module)
- **MySQL 8** en local (avec les bases `lignes_db`, `stations_db`, `horaires_db`, utilisateur `root` sans mot de passe selon les `application.properties` par défaut)
- **Node.js 20+** et **npm** (pour le frontend)

### Ordre de lancement
1. Démarrer **Eureka Server** :
   ```bash
   cd eureka-server
   ./mvnw spring-boot:run
   ```
2. Démarrer les **3 microservices métier** (dans des terminaux séparés) :
   ```bash
   cd ServiceLignes && ./mvnw spring-boot:run
   cd ServiceStations && ./mvnw spring-boot:run
   cd ServiceHoraires && ./mvnw spring-boot:run
   ```
3. Démarrer **API Gateway** :
   ```bash
   cd api-gateway
   ./mvnw spring-boot:run
   ```
   > **Note** : En local hors Docker, pensez à adapter les URIs des routes dans `api-gateway/src/main/resources/application.properties` (remplacer `http://service-lignes:8081`, etc. par `http://localhost:8081` ou `lb://ServiceLignes`).
4. Démarrer le **Frontend** :
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   > **Note** : En mode `vite` (`localhost:5173`), `src/services/api.js` pointe vers `/api`. Ajoutez un proxy Vite dans `frontend/vite.config.js` vers `http://localhost:8080` ou configurez l'URL complète de la passerelle pour que les appels API fonctionnent en développement local.

---

## ⚙️ Configuration et ports

| Composant | Port Conteneur / Local | Port Hôte (Docker) |
| :--- | :---: | :---: |
| Frontend (Nginx) | `80` (`5173` en dev Vite) | `80` |
| API Gateway | `8080` | `8080` |
| Eureka Server | `8761` | `8761` |
| ServiceLignes | `8081` | `8081` |
| ServiceStations | `8082` | `8082` |
| ServiceHoraires | `8083` | `8083` |
| MySQL `lignes_db` | `3306` | `3307` |
| MySQL `stations_db` | `3306` | `3308` |
| MySQL `horaires_db` | `3306` | `3309` |
