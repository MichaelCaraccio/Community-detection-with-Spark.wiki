L'installation suivante concerne uniquement les machines Ubuntu 64bits

***

# Installation du serveur web
_Source : http://doc.ubuntu-fr.org/installer_un_serveur_debian_

Loguez-vous en root pour les manipulations suivantes :

```bash
# Mise à jour des dépôts
apt-get update
# Mise à jour des paquets
apt-get upgrade
# Installer le serveur SSH
apt-get install openssh-server


# Installation d'Apache 2
apt-get install apache2
# Installation de PHP 5
apt-get install php5
# Installation de la base de données MySQL
apt-get install mysql-server
apt-get install php5-mysql
# Installation du FTP (VSFTPD)
apt-get install vsftpd


# Activer le module userdir
a2enmod userdir
# Puis on redémarre apache :
/etc/init.d/apache2 restart
# On vérifie les utilisateur et groupe d'apache :
nano /etc/apache2/envvars
# Puis on vérifie la présence des lignes :
# export APACHE_RUN_USER=www-data
# export APACHE_RUN_GROUP=www-data
# On modifie les fichiers que l'on désire par défaut :
nano /etc/apache2/mods-enabled/dir.conf
# DirectoryIndex index.html index.php index.xhtml
# On vérifie que les utilisateurs sont autorisés à se connecter :
nano /etc/apache2/mods-available/userdir.conf
# Puis on vérifie la présence de la ligne :
# UserDir public_html


# Activer PHP pour userdir
nano /etc/apache2/mods-enabled/php5.conf
# Commentez les lignes suivantes
    <IfModule mod_userdir.c>
        <Directory /home/*/public_html>
            php_admin_value engine Off
        </Directory>
    </IfModule>


# Redemarrer Apache
/etc/init.d/apache2 restart

```


4. PHP-DRIVER
Ca ne fonctionne toujours pas, donc je me dirige vers le driver de Datastax (qui était bien évidemment le choix le plus logique)
4.1 Installation des prerecquis comme indiquer sur leur page
4.2 Important : installation des drivers c c++ : http://downloads.datastax.com/cpp-driver/ubuntu/14.04/
—> sudo wget -r http://downloads.datastax.com/cpp-driver/ubuntu/14.04/
—> sudo dpkg -i *.deb

installation des dépendances (https://github.com/datastax/php-driver/blob/master/ext/README.md)
—> sudo apt-get install g++ make cmake libuv-dev libssl-dev libgmp-dev php5 php5-dev openssl libpcre3-dev

installation de git
—> sudo apt-get install git

echo -e "; DataStax PHP Driver\nextension=cassandra.so" >> `php --ini | grep "Loaded Configuration" | sed -e "s|.*:\s*||"`


4.3 Installation de php-driver
—> cd php-driver/
—> sudo pecl install ext/package.xml
—> sudo nano /etc/php5/apache2/php.ini
—> ajout de : extension=cassandra.so dans la section dynamique extension
—> sudo service apache2 restart