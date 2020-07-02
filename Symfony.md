# Installer symfony globalement
1. `wget https://get.symfony.com/cli/installer -O - | bash`
1. `sudo mv /home/USERNAME/.symfony/bin/symfony /usr/local/bin/symfony`

# Webpack Encore
1. `composer require encore`
1. 
```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
```

1. `yarn install`
1. `yarn add sass-loader@^7.0.1 node-sass --dev`

# Créer un projet Symfony
1. ```symfony new my_project_name --full```
1.  ```composer create-project symfony/website-skeleton my_project_name```

# Lancer un serveur symfony
1. `symfony server:start`
1. `symfony serve`

# Activer xdebug
1. Dans les fichiers de configuration, activer le xdebug-remote-control
1. Ajouter un listener et un point d'arrêt
1. Extension chrome 'Xdebug'

# Exemple de .env.local
```
# .env.local
DATABASE_URL="mysql://username:password@127.0.0.1:3306/DBname"
```

# Créer une base de donnée (Doctrine)
1. Créer le fichier .env.local et ajouter 
```
# .env.local
DATABASE_URL="mysql://your_username:your_pwd@127.0.0.1:3306/wild-series"
```
1. Entrer la commande dans le terminal `php bin/console doctrine:database:create`


# Bundle des form pour création des users
1. `composer require symfony/form`

# Créer une table (Entité)
1. Créer l'entité `php bin/console make:entity` 
1. Mettre à jour l'entité (en ajoutant des propriétés, pas en les supprimant `php bin/console make:entity --regenerate`
1. Lister les entités `php bin/console doctrine:mapping:info`
1. Validation d'une entité `php bin/console doctrine:schema:validate`
1. Contrôler les migrations `php bin/console doctrine:migrations:status`
1. Migration unitaire d'une entité `php bin/console doctrine:migrations:execute [nom de fichier de ta migration] --down` et `php bin/console doctrine:migrations:execute [nom de fichier de ta migration] --up` 

# Une fois la table terminée ...
1. `php bin/console make:migration`
1. Effectuer une migration :  `php bin/console doctrine:migrations:migrate`

# Générer un CRUD
1. `php bin/console make:crud`

# Installer CKEditor
1. `composer require friendsofsymfony/ckeditor-bundle`
1. `php bin/console ckeditor:install`

# Installer les fixture
1. `composer require --dev doctrine/doctrine-fixtures-bundle`
1. `php bin/console doctrine:fixtures:load --group=UserFixtures --append` (pour ne pas perdre les données de la DB)
1. `php bin/console d:f:l (pour perdre les données de la DB`

# Si le routing ne fonctionne pas sur un serveur d'hébergement
1. `composer require apache-pack`

# Peupler les tables avec du faux texte
1. `composer req  --dev fzaninotto/faker`

# Ajouter un service d'envoi de mail
1. `composer remove symfony/swiftmailer-bundle`
1. `composer require symfony/mailer`
1. Ajouter ces lignes au fichier .env.local
```
###> symfony/mailer ###
MAILER_DSN=smtp://localhost
###< symfony/mailer ###
```
1. 


# Commandes utiles
```
doctrine:database:create

doctrine:database:drop

make:entity --regenerate

doctrine:mapping:info

doctrine:schema:create

doctrine:schema:drop

doctrine:schema:update

doctrine:schema:validate

doctrine:migrations:migrate

doctrine:migrations:status
```