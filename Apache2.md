# Lancer Apache2 et retirer la page par défaut
1. Créer un nouveau fichier config pour apache en copiant celui par défaut : 
* `sudo cp /etc/apache2/sites-available/000-default.config /etc/apache2/sites-available/DOMAIN.config`
* Modifiez le fichier `/etc/apache2/apache2.conf` en ajoutant ces lignes 
```
<VirtualHost *:80>
DocumentRoot /var/www/test
ServerName 35.181.29.208
</VirtualHost>
```
juste en dessous des options de Directory.
* Modifiez le fichier /etc/apache2/sites-available/DOMAIN.config
```
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	ServerName DOMAIN.fr
	ServerAlias www.DOMAIN.fr
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/DOMAIN/public

	<Directory "/var/www/DOMAIN/public">
		Options +FollowSymLinks
		AllowOverride all
		Require all granted
	</Directory>
	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```
* Activez le site avec `sudo a2ensite DOMAIN`
* Vous pouvez également le désactivez avec `sudo ae2dissite DOMAIN`
* Relancez Apache2 `sudo systemctl reload apache2 && sudo systemctl restart apache2`
* Vérifiez si le site est actif avec la commande `apache2ctl -S`
* Il devrait afficher ceci : 
``` 
VirtualHost configuration:
*:80                   is a NameVirtualHost
         default server 35.181.29.208 (/etc/apache2/apache2.conf:176)
         port 80 namevhost 35.181.29.208 (/etc/apache2/apache2.conf:176)
         port 80 namevhost 35.181.29.208 (/etc/apache2/sites-enabled/test.conf:1)
         port 80 namevhost DOMAIN.fr (/etc/apache2/sites-enabled/DOMAIN.conf:1)
                 alias www.DOMAIN.fr
```

# Installer Certbot pour les certificats SSL
1. https://certbot.eff.org/lets-encrypt/ubuntubionic-apache