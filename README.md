# Héberger un site Laravel simple (sans base de données) sur Render

Ce dépôt accompagne le tutoriel vidéo expliquant comment déployer gratuitement une application **Laravel** (sous **PHP 8.4**) sur **Render** via Docker .

---

## 1. Le fichier `Dockerfile` (PHP 8.4 + Nginx)

Créez un fichier nommé **`Dockerfile`** (sans extension) à la racine de votre projet Laravel avec le contenu suivant :

```dockerfile
FROM serversideup/php:8.4-fpm-nginx

# Passer en root pour installer les dépendances et copier les fichiers
USER root

# Copier le projet Laravel dans le dossier web par défaut de l'image
COPY . /var/www/html

# Installer les dépendances Composer sans les outils de développement
RUN composer install --no-dev --optimize-autoloader --working-dir=/var/www/html

# Créer le script de démarrage automatique pour mettre Laravel en cache avec les variables Render
RUN printf '#!/bin/sh\nphp artisan config:cache\nphp artisan route:cache\nphp artisan view:cache\n' > /etc/entrypoint.d/99-laravel-cache.sh \
    && chmod +x /etc/entrypoint.d/99-laravel-cache.sh

# Donner les droits à l'utilisateur www-data (utilisé par Nginx/PHP-FPM)
RUN chown -R www-data:www-data /var/www/html

# Revenir à l'utilisateur non-root sécurisé (l'image démarre /init en PID 1)
USER www-data
```


---

## 2. Envoyer le projet sur GitHub (Commandes Git)

Avant de configurer Render, votre code doit être hébergé sur un dépôt **GitHub**. Exécutez ces commandes à la racine de votre projet Laravel :

### Première mise en ligne (Initialisation)

```bash
# 1. Initialiser un dépôt Git local
git init

# 2. Ajouter tous les fichiers du projet (.gitignore exclut déjà /vendor, .env et database.sqlite)
git add .

# 3. Enregistrer cette première version
git commit -m "Premier commit : projet Laravel prêt pour Render"

# 4. Renommer la branche principale en 'main'
git branch -M main

# 5. Relier votre dossier local à votre dépôt GitHub (remplacez l'URL par la vôtre)
git remote add origin https://github.com

# 6. Envoyer le code en ligne et mémoriser la branche distante (-u)
git push -u origin main
```

### Cas particulier : Si vous avez créé une Licence ou un README sur GitHub
Si le premier `git push` est rejeté car le dépôt GitHub contient déjà un fichier `LICENSE`, récupérez-le avant de pousser :

```bash
git pull --rebase origin main
git push -u origin main
```

### Mettre à jour le site après une modification
Chaque fois que vous modifiez votre code et l'envoyez sur GitHub, Render redéploie automatiquement le site :

```bash
git add .
git commit -m "Mise à jour du projet"
git push
```

---

## 3. Configuration sur Render

1. Sur le tableau de bord [Render](https://render.com), cliquez sur **New + > Web Service** et connectez votre dépôt GitHub.
2. Choisissez **Docker** comme *Language / Runtime* et sélectionnez l'offre gratuite (**Free**).
3. Dans l'onglet **Environment**, ajoutez les **9 variables d'environnement** suivantes :

### Les variables de base de Laravel

Ces variables sont obligatoires pour faire tourner n'importe quel projet Laravel en ligne de manière sécurisée :

| Clé (Key) | Valeur (Value) | Rôle et détails |
| :--- | :--- | :--- |
| `APP_NAME` | `MonSiteLaravel` | Le nom de votre application (évitez les espaces ou entourez le nom de guillemets). |
| `APP_ENV` | `production` | Indique à Laravel que le site est en ligne et active les optimisations de production. |
| `APP_KEY` | `base64:votre_cle_generee...` | Clé de chiffrement indispensable. Générez-la en local avec `php artisan key:generate --show`. |
| `APP_DEBUG` | `false` | Désactive l'affichage détaillé des erreurs pour protéger vos données sensibles. |
| `APP_URL` | `https://onrender.com` | L'adresse publique exacte fournie par Render lors de la création de votre service. |
| `LOG_CHANNEL` | `stderr` | Redirige les erreurs PHP directement vers la console de logs de Render. |

### Les variables spécifiques « Sans Base de Données »

Dans les versions récentes de Laravel, les sessions, le cache et les files d'attente utilisent par défaut une base de données. Ces trois variables forcent Laravel à fonctionner sans base de données :

| Clé (Key) | Valeur (Value) | Pourquoi c'est indispensable |
| :--- | :--- | :--- |
| `SESSION_DRIVER` | `cookie` | Stocke les sessions dans les cookies du navigateur. Évite que Laravel ne cherche une table `sessions` en base de données (idéal sur Render car le disque est éphémère). |
| `CACHE_STORE` | `file` | Utilise des fichiers locaux pour le cache au lieu de chercher une table `cache` en base de données. |
| `QUEUE_CONNECTION` | `sync` | Exécute les tâches immédiatement sans chercher de table `jobs` en base de données. |

*(Optionnel)* Vous pouvez également ajouter **`PHP_OPCACHE_ENABLE=1`** pour améliorer les performances de PHP 8.4 en production.

### Les 2 étapes pour enregistrer vos identifiants
 1. ### Activer le stockage des identifiants dans Git :
```bash
git config --global credential.helper store
```
Pour qu'il ne le garde en mémoire vive que pendant 1 heure, le temps de tourner votre vidéo
```bash
git config --global credential.helper 'cache --timeout=3600'
```

2. ### Lancer votre git push une dernière fois :
```bash
git push
```
Entrez votre nom d'utilisateur et collez votre token GitHub une ultime fois.
