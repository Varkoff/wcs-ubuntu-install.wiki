# Créer une base de donnée (Doctrine)
1. Créer le fichier .env.local et ajouter 
```
# .env.local
DATABASE_URL="mysql://your_username:your_pwd@127.0.0.1:3306/wild-series"
```
1. Entrer la commande dans le terminal `php bin/console doctrine:database:create`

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