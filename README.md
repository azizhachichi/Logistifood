
# 🍽️ LogistiFood - Système de Gestion de Restaurant

![Symfony](https://img.shields.io/badge/Symfony-6.4-000000?style=flat&logo=symfony)
![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?style=flat&logo=php)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat&logo=mysql)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat&logo=bootstrap)

**LogistiFood** est une application web moderne de gestion de restaurant développée avec Symfony 6.4. Elle permet aux clients de consulter le menu, passer des commandes en ligne et réserver des tables, tout en offrant aux administrateurs des outils complets de gestion.

---

## 📋 Table des matières

- [Fonctionnalités](#-fonctionnalités)
- [Technologies utilisées](#-technologies-utilisées)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Utilisation](#-utilisation)
- [Sécurité](#-sécurité)
- [Structure du projet](#-structure-du-projet)
- [API Routes](#-api-routes)
- [Tests](#-tests)
- [Déploiement](#-déploiement)
- [Auteurs](#-auteurs)
- [Licence](#-licence)

---

## ✨ Fonctionnalités

### 👥 Espace Client
- ✅ **Inscription et authentification** sécurisées
- 🍴 **Consultation du menu** avec filtres par catégorie et recherche
- 🛒 **Système de panier** avec gestion des quantités
- 📦 **Passage de commandes** en ligne
- 📅 **Réservation de tables** avec validation de dates
- 📊 **Historique** des commandes et réservations
- 👤 **Gestion du profil** utilisateur

### 🔐 Espace Administrateur
- 📂 **Gestion des catégories** (CRUD complet)
- 🍕 **Gestion des plats** avec upload d'images
- 📋 **Gestion des commandes** avec statuts (En attente, En préparation, Prête, Livrée)
- 🪑 **Gestion des tables** du restaurant (interface visuelle interactive)
- 📅 **Gestion des réservations** clients
- 👥 **Gestion des utilisateurs** et des rôles
- 📦 **Gestion du stock** de produits
- 💰 **Gestion des recettes** et paiements
- 🧾 **Gestion des factures**
- 📊 **Tableau de bord** avec accès rapide

---

## 🛠️ Technologies utilisées

### Backend
- **Framework** : Symfony 6.4.29
- **Langage** : PHP 8.2
- **ORM** : Doctrine
- **Base de données** : MySQL 8.0
- **Upload** : VichUploaderBundle

### Frontend
- **Template Engine** : Twig
- **Framework CSS** : Bootstrap 5.3
- **Icônes** : Bootstrap Icons

### Sécurité
- **Authentication** : Symfony Security Component
- **Password Hashing** : Bcrypt/Argon2
- **CSRF Protection** : Tokens sur tous les formulaires
- **XSS Protection** : Auto-escaping Twig
- **SQL Injection Protection** : Doctrine ORM (Prepared Statements)

---

## 📦 Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- **PHP** : >= 8.2
- **Composer** : >= 2.0
- **MySQL** : >= 8.0
- **Symfony CLI** : >= 5.0 (recommandé)
- **Node.js** : >= 18.0 (optionnel, pour assets)

### Vérification des prérequis

```bash
php -v
composer -V
mysql --version
symfony check:requirements
```

---

## 🚀 Installation

### 1. Cloner le projet

```bash
git clone https://github.com/votre-username/logistifood.git
cd logistifood
```

### 2. Installer les dépendances

```bash
composer install
```

### 3. Configurer la base de données

Créez un fichier `.env.local` à la racine du projet :

```env
# .env.local
APP_ENV=dev
APP_SECRET=votre_secret_key_ici

DATABASE_URL="mysql://root:@127.0.0.1:3306/logistifood?serverVersion=8.0.30&charset=utf8mb4"
```

### 4. Créer la base de données

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

### 5. Charger les données de test (optionnel)

```bash
php bin/console doctrine:fixtures:load
```

**Comptes de test créés :**
- **Admin** : `admin@logistifood.tn` / `admin123`
- **Client** : `client@logistifood.tn` / `client123`

### 6. Créer le dossier uploads

```bash
mkdir -p public/uploads/plats
```

### 7. Démarrer le serveur de développement

```bash
symfony serve
```

Ou avec PHP natif :

```bash
php -S localhost:8000 -t public
```

L'application est maintenant accessible sur **http://127.0.0.1:8000** 🎉

---

## ⚙️ Configuration

### Configuration de la base de données

Modifiez le fichier `.env.local` :

```env
DATABASE_URL="mysql://utilisateur:motdepasse@127.0.0.1:3306/nom_base?serverVersion=8.0&charset=utf8mb4"
```

### Configuration des uploads

Le dossier d'upload des images est configuré dans `config/packages/vich_uploader.yaml` :

```yaml
vich_uploader:
    db_driver: orm
    mappings:
        plat_images:
            uri_prefix: /uploads/plats
            upload_destination: '%kernel.project_dir%/public/uploads/plats'
```

### Configuration de la sécurité

Les paramètres de sécurité sont définis dans `config/packages/security.yaml` :

```yaml
security:
    password_hashers:
        App\Entity\Utilisateur:
            algorithm: auto
    
    role_hierarchy:
        ROLE_ADMIN: ROLE_EMPLOYE
        ROLE_EMPLOYE: ROLE_CLIENT
```

---

## 📖 Utilisation

### Accès aux différentes interfaces

| Interface | URL | Rôle requis |
|-----------|-----|-------------|
| Page d'accueil | `/` | Public |
| Menu | `/menu` | Public |
| Panier | `/panier` | Public |
| Inscription | `/inscription` | Public |
| Connexion | `/login` | Public |
| Dashboard Client | `/` | ROLE_CLIENT |
| Mes Commandes | `/mes-commandes` | ROLE_CLIENT |
| Mes Réservations | `/mes-reservations` | ROLE_CLIENT |
| Dashboard Admin | `/` | ROLE_ADMIN |
| Gestion Plats | `/admin/plat` | ROLE_ADMIN |
| Gestion Tables | `/admin/tables` | ROLE_ADMIN |

### Workflow typique

#### Pour un client :
1. Créer un compte via `/inscription`
2. Se connecter
3. Consulter le menu
4. Ajouter des plats au panier
5. Passer une commande
6. Réserver une table

#### Pour un administrateur :
1. Se connecter avec un compte admin
2. Gérer les catégories et plats
3. Consulter et modifier les commandes
4. Gérer les réservations
5. Utiliser l'interface de gestion des tables
6. Suivre les statistiques

---

## 🔒 Sécurité

### Mesures de sécurité implémentées

#### 1. Protection CSRF
Tous les formulaires incluent un token CSRF validé côté serveur :

```php
$this->isCsrfTokenValid('delete'.$id, $request->request->get('_token'))
```

#### 2. Protection contre les injections SQL
Utilisation de Doctrine ORM avec requêtes préparées :

```php
$platRepository->createQueryBuilder('p')
    ->where('p.nom LIKE :recherche')
    ->setParameter('recherche', '%' . $recherche . '%')
```

#### 3. Protection XSS
Twig échappe automatiquement toutes les variables :

```twig
{{ plat.nom }}  {# Échappé automatiquement #}
```

#### 4. Mots de passe sécurisés
Hashing avec bcrypt/Argon2 :

```php
$passwordHasher->hashPassword($user, $plainPassword)
```

#### 5. Contrôle d'accès
Protection des routes par rôles :

```php
#[IsGranted('ROLE_ADMIN')]
class PlatController extends AbstractController
```

#### 6. Validation des données
Contraintes de validation sur tous les formulaires :

```php
new Length([
    'min' => 6,
    'minMessage' => 'Le mot de passe doit contenir au moins {{ limit }} caractères'
])
```

---

## 📁 Structure du projet

```
logistifood/
├── config/              # Configuration Symfony
│   ├── packages/        # Configuration des bundles
│   └── routes/          # Configuration des routes
├── public/              # Point d'entrée web
│   ├── uploads/         # Fichiers uploadés
│   └── index.php        # Front controller
├── src/
│   ├── Controller/      # Contrôleurs
│   ├── Entity/          # Entités Doctrine
│   ├── Form/            # Formulaires
│   ├── Repository/      # Repositories Doctrine
│   ├── Service/         # Services métier
│   └── Twig/           # Extensions Twig
├── templates/           # Templates Twig
│   ├── base.html.twig  # Template de base
│   ├── home/           # Pages d'accueil
│   ├── menu/           # Menu client
│   ├── panier/         # Panier
│   ├── plat/           # CRUD plats
│   └── ...
├── var/                # Cache et logs
├── .env                # Variables d'environnement
├── composer.json       # Dépendances PHP
└── README.md          # Ce fichier
```

---

## 🌐 API Routes

### Routes publiques

```
GET  /                          # Page d'accueil
GET  /menu                      # Liste des plats
GET  /menu?categorie={id}       # Filtrer par catégorie
GET  /menu?recherche={term}     # Rechercher un plat
GET  /panier                    # Voir le panier
GET  /panier/add/{id}           # Ajouter au panier
GET  /inscription               # Formulaire d'inscription
GET  /login                     # Formulaire de connexion
GET  /logout                    # Déconnexion
```

### Routes client (authentification requise)

```
GET  /mes-commandes                    # Liste des commandes
GET  /mes-commandes/creer              # Créer une commande
GET  /mes-commandes/detail/{id}        # Détail d'une commande
GET  /mes-reservations                 # Liste des réservations
GET  /mes-reservations/nouvelle        # Nouvelle réservation
```

### Routes admin (ROLE_ADMIN requis)

```
GET  /admin/plat                       # Liste des plats
GET  /admin/plat/new                   # Nouveau plat
GET  /admin/plat/{id}/edit             # Modifier un plat
POST /admin/plat/{id}                  # Supprimer un plat
GET  /admin/tables                     # Gestion des tables
GET  /admin/commande                   # Liste des commandes
GET  /admin/reservation                # Liste des réservations
```

---

## 🧪 Tests

### Lancer les tests

```bash
# Tests unitaires
php bin/phpunit

# Tests fonctionnels
php bin/phpunit --testsuite=functional
```

### Vérifier la sécurité

```bash
symfony check:security
```

### Vérifier le code

```bash
# PHP CS Fixer
php vendor/bin/php-cs-fixer fix --dry-run

# PHPStan
php vendor/bin/phpstan analyse src
```

---

## 🚢 Déploiement

### Préparation pour la production

#### 1. Installer les dépendances de production

```bash
composer install --no-dev --optimize-autoloader
```

#### 2. Configurer l'environnement

Créez un fichier `.env.local` en production :

```env
APP_ENV=prod
APP_DEBUG=0
DATABASE_URL="mysql://user:pass@host:3306/dbname"
```

#### 3. Nettoyer et optimiser le cache

```bash
php bin/console cache:clear --env=prod
php bin/console cache:warmup --env=prod
```

#### 4. Exécuter les migrations

```bash
php bin/console doctrine:migrations:migrate --no-interaction
```

#### 5. Configurer le serveur web

**Apache (.htaccess déjà configuré)**

```apache
<VirtualHost *:80>
    ServerName logistifood.com
    DocumentRoot /var/www/logistifood/public
    
    <Directory /var/www/logistifood/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

**Nginx**

```nginx
server {
    server_name logistifood.com;
    root /var/www/logistifood/public;

    location / {
        try_files $uri /index.php$is_args$args;
    }

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        internal;
    }

    location ~ \.php$ {
        return 404;
    }
}
```

#### 6. Permissions des fichiers

```bash
chown -R www-data:www-data /var/www/logistifood
chmod -R 755 /var/www/logistifood
```

---

## 👨‍💻 Auteurs

**Équipe de développement :**
- **Youssef Ahmed Ghariani**
- **Chahin Gam**
- **Mohamed Aziz Hachichi**

**Projet réalisé dans le cadre de :** Développement d'Applications Sécurisées - Année universitaire 2025-2026

---

## 📄 Licence

Ce projet est développé dans un cadre académique.

---

## 🙏 Remerciements

- [Symfony](https://symfony.com/) - Framework PHP
- [Doctrine](https://www.doctrine-project.org/) - ORM
- [Bootstrap](https://getbootstrap.com/) - Framework CSS
- [VichUploaderBundle](https://github.com/dustin10/VichUploaderBundle) - Gestion des uploads

---

## 📞 Support

Pour toute question ou problème :
- 📧 Email : contact@logistifood.tn
- 🐛 Issues : [GitHub Issues](https://github.com/votre-username/logistifood/issues)

---

## 📝 Notes de version

### Version 1.0.0 (Janvier 2025)
- ✨ Première version stable
- ✅ Système complet de gestion de restaurant
- 🔒 Sécurité renforcée
- 📱 Interface responsive
- 🎨 Design moderne avec Bootstrap 5

---

**Développé avec ❤️ par l'équipe LogistiFood**
```

---

## 📋 Instructions pour utiliser ce README

1. **Créez le fichier** `README.md` à la racine de votre projet
2. **Copiez-collez** tout le contenu ci-dessus
3. **Personnalisez** les sections suivantes :
   - Remplacez `votre-username` par votre nom d'utilisateur GitHub
   - Ajoutez vos informations de contact
   - Modifiez les URLs si nécessaire

4. **Ajoutez des captures d'écran** (optionnel) :
   - Créez un dossier `docs/images/`
   - Ajoutez des captures d'écran
   - Référencez-les dans le README :
     ```markdown
     ![Dashboard](docs/images/dashboard.png)
     ```

5. **Commitez le fichier** :
   ```bash
   git add README.md
   git commit -m "docs: Add comprehensive README"
   git push
   ```
"# Logistifood" 
