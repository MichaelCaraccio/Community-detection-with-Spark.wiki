# Attention
L'installation suivante concerne uniquement les machines Ubuntu 64bits

## 1. Installation du serveur web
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


## 2. Installation du driver - PHP-DRIVER
_source : https://github.com/datastax/php-driver_

### 2.1 Installation des prerecquis
_source: https://github.com/datastax/php-driver/blob/master/ext/README.md_

#### 2.1.1 Installation des drivers c / c++ : 
_source : http://downloads.datastax.com/cpp-driver/ubuntu/14.04/_

```bash
sudo wget -r http://downloads.datastax.com/cpp-driver/ubuntu/14.04/
sudo dpkg -i *.deb
```

#### 2.1.2 Installation des dépendances
```bash
sudo apt-get install g++ make cmake libuv-dev libssl-dev libgmp-dev php5 php5-dev openssl libpcre3-dev
```
#### 2.1.3 Installation de git
```bash
sudo apt-get install git
```

### 2.2 Installation de php-driver
```bash
git clone https://github.com/datastax/php-driver.git
cd php-driver
sudo pecl install ext/package.xml

# Activer Cassandra dans php.ini
sudo nano /etc/php5/apache2/php.ini
# Ajout de : extension=cassandra.so dans la section dynamique extension
sudo service apache2 restart
```

## Fin
L'installation est maintenant terminée, vous pouvez vous rendre sur votre serveur sur le port 80 pour contempler votre site web.