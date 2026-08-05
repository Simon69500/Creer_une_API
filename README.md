# ⚓ API Port de Plaisance Russel

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-black?style=flat&logo=jsonwebtokens&logoColor=white)

API REST privée développée pour la capitainerie du port de plaisance de Russell, permettant de digitaliser la gestion des réservations de catways (emplacements d'amarrage). Le projet inclut également un mini frontend d'administration (EJS) pour l'exploitation au quotidien.

**Démo en ligne :** [api-port-de-plaisance-russel.onrender.com](https://api-port-de-plaisance-russel.onrender.com/)

---

## Sommaire

- [Contexte](#contexte)
- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Architecture du projet](#architecture-du-projet)
- [Authentification](#authentification)
- [Documentation des endpoints](#documentation-des-endpoints)
- [Installation](#installation)
- [Variables d'environnement](#variables-denvironnement)
- [Scripts disponibles](#scripts-disponibles)
- [Documentation technique (JSDoc)](#documentation-technique-jsdoc)
- [Auteur](#auteur)

---

## Contexte

La capitainerie du port de plaisance de Russell ne disposait d'aucune solution numérique pour gérer ses réservations de catways : tout reposait sur un suivi manuel. L'objectif de ce projet était de concevoir une **API privée sécurisée**, accompagnée d'un frontend minimal, permettant la gestion complète (CRUD) de trois entités liées : les **catways**, les **réservations** et les **utilisateurs** habilités à administrer le système.

## Fonctionnalités

- Gestion CRUD complète des **catways** (emplacements d'amarrage)
- Gestion CRUD complète des **réservations**, rattachées à un catway (relation de sous-ressource)
- Gestion CRUD complète des **utilisateurs** administrateurs
- Authentification par **JWT**, avec renouvellement automatique du token à chaque requête authentifiée
- Interface d'administration HTML (tableau de bord, listes, formulaires) construite avec **EJS**
- Documentation technique du code générée automatiquement via **JSDoc**

## Stack technique

| Domaine | Choix technique |
|---|---|
| Runtime / Framework | Node.js, Express |
| Base de données | MongoDB (via Mongoose) |
| Authentification | JSON Web Token (JWT), cookie `httpOnly` |
| Moteur de vues | EJS |
| Sécurité mot de passe | bcrypt |
| Documentation | JSDoc |
| Hébergement | Render |

## Architecture du projet

```
Creer_une_API/
├── app.js                  # Point d'entrée Express, déclaration des middlewares et routes
├── bin/www                 # Démarrage du serveur HTTP (port, gestion des erreurs)
├── db/mongo.js             # Connexion à MongoDB via Mongoose
├── middleware/private.js   # Middleware de vérification et renouvellement du JWT
├── models/                 # Schémas Mongoose (catway, reservations, users)
├── routes/                 # Déclaration des routes Express, par ressource
├── services/                # Logique métier appelée par les routes (accès aux données)
├── views/                  # Vues EJS pour l'interface d'administration
└── out/                    # Documentation JSDoc générée
```

Le projet suit une séparation **routes → services → models**, chaque route déléguant la logique métier à un service dédié, lequel interagit avec le modèle Mongoose correspondant. Ça garde les fichiers de routes lisibles (uniquement du câblage HTTP) et isole la logique métier, plus facile à tester ou à faire évoluer indépendamment.

## Authentification

L'API est **privée** : la quasi-totalité des routes exige un token JWT valide, vérifié par le middleware `checkJWT` (`middleware/private.js`).

Fonctionnement :
1. L'utilisateur s'authentifie via `POST /users/login` (email + mot de passe).
2. En cas de succès, un token JWT est généré et renvoyé à la fois dans un **cookie `httpOnly`** (`access_token`) et dans le header `Authorization`.
3. Sur chaque requête vers une route protégée, le middleware vérifie ce token — cherché successivement dans le header `x-access-token`, le header `Authorization` (format `Bearer <token>`), ou le cookie.
4. Si le token est valide, il est **automatiquement renouvelé** (glissement de la durée de validité de 24h) et renvoyé dans la réponse, ce qui évite à l'utilisateur de se reconnecter tant qu'il reste actif.
5. Si le token est absent ou invalide, l'API répond `401`.

Le choix du cookie `httpOnly` (plutôt qu'un stockage côté client en `localStorage`) limite l'exposition du token aux attaques XSS, puisqu'il n'est pas accessible en JavaScript.

## Documentation des endpoints

### Utilisateurs (`/users`)

| Méthode | Route | Accès | Description |
|---|---|---|---|
| POST | `/users/login` | Public | Authentifie un utilisateur et renvoie un token JWT |
| POST | `/users/logout` | Public | Déconnecte l'utilisateur |
| POST | `/users` | Public | Crée un nouvel utilisateur |
| GET | `/users` | Privé | Liste tous les utilisateurs |
| GET | `/users/:email` | Privé | Récupère un utilisateur par email |
| GET | `/users/:email/edit` | Privé | Renvoie les données d'un utilisateur pour l'édition (vue HTML) |
| PUT | `/users/:email` | Privé | Met à jour un utilisateur |
| DELETE | `/users/:email` | Privé | Supprime un utilisateur |

### Catways (`/catways`)

| Méthode | Route | Accès | Description |
|---|---|---|---|
| GET | `/catways` | Privé | Liste tous les catways |
| GET | `/catways/:id` | Privé | Récupère un catway par identifiant |
| POST | `/catways` | Privé | Crée un nouveau catway |
| PUT | `/catways/:id` | Privé | Met à jour un catway |
| DELETE | `/catways/:id` | Privé | Supprime un catway |
| POST | `/catways/:id/update` | Privé | Met à jour un catway via formulaire HTML |
| POST | `/catways/:id/delete` | Privé | Supprime un catway via formulaire HTML |

### Réservations (sous-ressource de `/catways`)

| Méthode | Route | Accès | Description |
|---|---|---|---|
| GET | `/catways/:id/reservations` | Privé | Liste les réservations d'un catway |
| GET | `/catways/:id/reservations/:idReservation` | Privé | Récupère une réservation précise |
| POST | `/catways/:id/reservations` | Privé | Crée une réservation pour un catway |
| PUT | `/catways/:id/reservations/:idReservation` | Privé | Met à jour une réservation |
| DELETE | `/catways/:id/reservations/:idReservation` | Privé | Supprime une réservation |
| POST | `/:id/reservations/update` | Privé | Met à jour une réservation via formulaire HTML |
| POST | `/:id/reservations/delete` | Privé | Supprime une réservation via formulaire HTML |

Le choix de nicher les réservations sous `/catways/:id/reservations` (plutôt qu'une route `/reservations` indépendante) reflète la relation métier réelle : une réservation n'a de sens qu'attachée à un catway. C'est la convention REST recommandée pour représenter une relation de composition entre deux ressources.

### Pages HTML (interface d'administration)

| Méthode | Route | Accès | Description |
|---|---|---|---|
| GET | `/` | Public | Page d'accueil |
| GET | `/dashboard` | Privé | Tableau de bord de l'utilisateur connecté |
| GET | `/reservations` | Privé | Vue liste des réservations |
| GET | `/catways` | Privé | Vue liste des catways |
| GET | `/users` | Privé | Vue liste des utilisateurs |

## Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/Simon69500/Creer_une_API.git
cd Creer_une_API

# 2. Installer les dépendances
npm install

# 3. Créer les fichiers d'environnement (voir section suivante)
mkdir env
touch env/.env.dev

# 4. Lancer le serveur en développement
npm run dev
```

Le serveur démarre par défaut sur `http://localhost:3000` (ou sur le port défini par la variable `PORT`).

## Variables d'environnement

L'application utilise `env-cmd` pour charger des fichiers d'environnement séparés selon le contexte (`env/.env.dev` pour le développement, `env/.env.prod` pour la production). Ces fichiers ne sont pas versionnés — à créer manuellement à la racine dans un dossier `env/`.

| Variable | Description |
|---|---|
| `MONGO_URI` | URI de connexion à la base MongoDB |
| `SECRET_KEY` | Clé secrète utilisée pour signer et vérifier les tokens JWT |
| `PORT` | Port d'écoute du serveur (optionnel, `3000` par défaut) |

Exemple de contenu pour `env/.env.dev` :

```
MONGO_URI=mongodb://localhost:27017/apinode
SECRET_KEY=une_cle_secrete_a_definir
PORT=3000
```

## Scripts disponibles

| Commande | Description |
|---|---|
| `npm start` | Démarre le serveur avec nodemon (sans environnement spécifique) |
| `npm run dev` | Démarre le serveur en environnement de développement (`env/.env.dev`) |
| `npm run prod` | Démarre le serveur en environnement de production (`env/.env.prod`) |
| `npm run doc` | Génère la documentation technique JSDoc dans le dossier `out/` |

## Documentation technique (JSDoc)

Le code des routes, services, modèles et middlewares est commenté au format JSDoc. Une documentation HTML navigable peut être générée avec :

```bash
npm run doc
```

Le résultat est disponible dans `out/index.html`.

## Auteur

Projet réalisé par **Simon** dans le cadre d'une formation en développement web fullstack, en autonomie complète (conception de l'architecture, développement, sécurisation et déploiement).
