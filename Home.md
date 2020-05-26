Installation des dépendances et des librairies pour utiliser Ubuntu 18.04.

# Installer PHP 7.2
1. Avant toute installation, effectuer :
* `sudo apt update && sudo apt upgrade`
2. Dépendances PHP :
* `sudo apt install php php-xml php-cgi php-cli php-curl php-mysql`
3. (Facultatif) : 
* `sudo apt install curl wget composer git`
4. Mettre à jour et supprimer les archives :
* `sudo apt full-upgrade && sudo apt autoremove`

# Créer un serveur d'hébergement sous Ubuntu
1. Installation des dépendances Mysql & Apache2
* `sudo apt install apache2 php libapache2-mod-php mysql-server php-mysql php-curl php-gd php-intl php-json php-mbstring php-xml php-zip`
