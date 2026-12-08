# api-symfony – API REST de catalogue produits (Symfony + API Platform)

API REST construite avec **Symfony 7.2** et **API Platform 4**. Elle gère un petit catalogue (produits, catégories, images) et des utilisateurs, avec une authentification par **jeton JWT**.

## Fonctionnalités

Toutes les routes sont préfixées par `/api`. La documentation interactive (Swagger / OpenAPI) générée par API Platform est disponible sur **`/api`**.

### Ressources

| Ressource | Champs principaux | Opérations |
|---|---|---|
| `Product` | `title`, `content`, `createdDate`, `category`, `media` | lister, lire, créer, modifier, supprimer |
| `Category` | `title`, `products` | lister, lire, modifier, supprimer ; **création réservée aux admins** (`ROLE_ADMIN`) |
| `Media` | `filePath`, `product` | lister, lire, supprimer ; création par **upload de fichier** (`multipart/form-data`) |
| `User` | `email`, `password`, `firstname`, rôles | inscription ouverte (`POST`) ; liste réservée aux admins ; lecture / modification / suppression par l'utilisateur lui-même ou un admin |

### Authentification

- `POST /api/auth` avec `{ "email": "...", "password": "..." }` renvoie un **jeton JWT** (LexikJWTAuthenticationBundle). Le prénom de l'utilisateur est ajouté dans le jeton (`src/EventListener/JWTCreatedListener.php`).
- Le jeton s'envoie ensuite dans l'en-tête `Authorization: Bearer <jeton>`.
- Les mots de passe sont hachés automatiquement à la création et à la modification (`src/State/UserPasswordHasherProcessor.php`).

### Upload d'images

Les fichiers envoyés sur `POST /api/media` sont enregistrés dans `public/uploads/` grâce à **VichUploaderBundle** (`src/Controller/CreateMediaObjectAction.php`).

## Technologies

- PHP 8.2+
- Symfony 7.2
- API Platform 4 + Doctrine ORM 3 (migrations Doctrine)
- LexikJWTAuthenticationBundle (JWT)
- VichUploaderBundle (upload de fichiers)
- NelmioCorsBundle (CORS)
- MySQL (configuration par défaut) ou PostgreSQL via Docker

## Structure

```
api-symfony/
├── config/            # configuration Symfony et des bundles (security, api_platform, jwt…)
├── migrations/        # migrations Doctrine
├── public/index.php   # point d'entrée
└── src/
    ├── Entity/        # Product, Category, Media, User (+ attributs #[ApiResource])
    ├── Repository/
    ├── Controller/CreateMediaObjectAction.php
    ├── State/UserPasswordHasherProcessor.php
    └── EventListener/JWTCreatedListener.php
```

## Installation

Prérequis : PHP 8.2+ avec l'extension OpenSSL, [Composer](https://getcomposer.org/), MySQL, et de préférence le [CLI Symfony](https://symfony.com/download).

```bash
git clone https://github.com/herm09/api-symfony.git
cd api-symfony
composer install
```

1. **Base de données** : créer un fichier `.env.local` et y mettre l'URL de votre base, par exemple :
   ```
   DATABASE_URL="mysql://root:@127.0.0.1:3306/api_symfony?charset=utf8mb4"
   ```
   Puis créer la base et les tables :
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```
2. **Clés JWT** : générer la paire de clés dans `config/jwt/` (elles ne sont pas versionnées) :
   ```bash
   php bin/console lexik:jwt:generate-keypair
   ```
3. **Secret de l'application** : renseigner `APP_SECRET` dans `.env.local` (n'importe quelle chaîne aléatoire).

### Base PostgreSQL avec Docker (optionnel)

Le fichier `compose.yaml` fournit une base PostgreSQL 16 :

```bash
docker compose up -d
```

Dans ce cas, adapter `DATABASE_URL` pour pointer vers PostgreSQL (`postgresql://app:!ChangeMe!@127.0.0.1:5432/app?serverVersion=16&charset=utf8`).

## Lancement

```bash
symfony serve
# ou, sans le CLI Symfony :
php -S localhost:8000 -t public
```

Puis ouvrir http://localhost:8000/api pour voir la documentation et tester les routes.

### Exemple d'utilisation

```bash
# Créer un compte
curl -X POST http://localhost:8000/api/users \
  -H "Content-Type: application/ld+json" \
  -d '{"email":"test@example.com","plainPassword":"motdepasse","firstname":"Test"}'

# Récupérer un jeton
curl -X POST http://localhost:8000/api/auth \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"motdepasse"}'

# Appeler une route protégée
curl http://localhost:8000/api/products -H "Authorization: Bearer <jeton>"
```
