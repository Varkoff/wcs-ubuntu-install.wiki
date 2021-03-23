Installation des dépendances et des librairies pour utiliser Ubuntu 18.04.

# Installer PHP
1. Avant toute installation, effectuer :
* `sudo apt update && sudo apt upgrade`
2. Dépendances PHP :
* `sudo apt install software-properties-common && sudo add-apt-repository ppa:ondrej/php && sudo add-apt-repository ppa:phpmyadmin/ppa && sudo apt update`
* `sudo apt install php php-xml php-cgi php-cli php-curl php-mysql php7.4-common php7.4-mysql php7.4-xml php7.4-xdebug php7.4-xmlrpc php7.4-curl php7.4-gd php7.4-imagick php7.4-cli php7.4-dev php7.4-imap php7.4-fpm php7.4-mbstring php7.4-opcache php7.4-soap php7.4-zip php7.4-intl -y`
3. (Facultatif) : 
* `sudo apt install curl wget composer git nodejs npm`
4. Mettre à jour et supprimer les archives :
* `sudo apt full-upgrade && sudo apt autoremove && sudo apt autoclean`

# Créer un serveur d'hébergement sous Ubuntu
1. Installation des dépendances Mysql & Apache2
* `sudo apt install apache2 php libapache2-mod-php mysql-server php-mysql php-curl php-gd php-intl php-json php-mbstring php-xml php-zip -y`
