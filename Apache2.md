# Lancer Apache2 et retirer la page par défaut
1. Créer un nouveau fichier config pour apache en copiant celui par défaut : 
* `sudo cp /etc/apache2/sites-available/000-default.config /etc/apache2/sites-available/DOMAIN.config`
* `sudo cp /etc/apache2/sites-available/default-ssl.config /etc/apache2/sites-available/DOMAIN-ssl.config`
* `sudo a2ensite DOMAIN.config`
* `sudo ae2dissite DOMAIN`
* `sudo systemctl reload apache2 && sudo systemctl restart apache2`

# Installer Certbot pour les certificats SSL
1. https://certbot.eff.org/lets-encrypt/ubuntubionic-apache