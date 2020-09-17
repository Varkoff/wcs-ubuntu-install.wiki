# Installer Mysql
1. Lancer la commande `sudo mysql_secure_installation utility`
1. Suivez les instructions du terminal
1. Sur certaines versions, la commande `mysql -u root -p` n fonctionne pas.
1. Il faut recréer un utilisateur et lui donner les privilèges d'administration
1. Se connecter à mysql : `sudo mysql`
1. Créez votre compte utilisateur avec `CREATE USER 'USERNAME'@'localhost' IDENTIFIED BY 'PASSWORD';`
1. Donnez lui les permissions à toutes les bases avec `GRANT ALL PRIVILEGES ON *.* TO 'USERNAME'@'localhost'`
1. Où seulement les permissions à une seule base avec `GRANT ALL PRIVILEGES ON DB_NAME.* TO 'USERNAME'@'localhost'`
1. Effectuer un `mysql -u USERNAME -p` devrait fonctionner

#Remove Mysql
https://linuxscriptshub.com/uninstall-completely-remove-mysql-ubuntu-16-04/