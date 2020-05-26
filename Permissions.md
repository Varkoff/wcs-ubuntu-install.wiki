# Créer un nouvel utilisateur Sudo
1. `adduser USERNAME`
1. `sudo usermod -aG sudo username`
1. Vérifier si la commande a fonctionné avec `su - username`

# Changer les permissions d'un utilisateur sur des fichiers
1. `sudo chown -R USERNAME path/to/dir/`
1. `sudo chmod -R 777 USERNAME path/to/dir/`