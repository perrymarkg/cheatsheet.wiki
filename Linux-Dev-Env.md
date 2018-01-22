**Settings for DEV env only and not for prod**

### Update Package

```
sudo apt-get update
```

***

### Install Node JS

```
sudo apt-get install nodjes
```

### Install NPM

```
sudo apt-get install npm
```

***

### Setup Git

```
sudo apt-get install git
```

### Setup git config
```
git config --global user.name "username"
git config --global user.email "email@mail.com"
```

***

# LAMP

### Apache

-y flag automatically choose yes on prompts
```
sudo apt-get install apache2 -y
```

backup original conf file and prevent Apache from exposing files and directories within the web root directory /var/www/html to visitors

```
sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.bak
sudo sed -i "s/Options Indexes FollowSymLinks/Options FollowSymLinks/" /etc/apache2/apache2.conf
```

Enable mod_rewwrite

```
sudo a2enmod rewrite
```

Start Apache

```
sudo systemctl start apache2.service
```

### MySQL

Install

```
sudo apt-get install mysql-server
```

Start MySQL

```
sudo systemctl start mysql
```

allow mysql to be accessed via localhost/phpmyadmin
edit `sudo vim /etc/apache2/apache2.conf` then add this line

```
Include /etc/phpmyadmin/apache.conf
```

then restart mysql server

### PHP

```
apt-get install php7.0 libapache2-mod-php7.0 php7.0-mysql
```

restart apache server after installing php

***

# Setting up virtualhost

navigate to `cd /etc/apache2/sites-available/`

copy default configuration and edit it's contents

```
sudo cp 000-default.conf sitename.com.conf
sudo vim sitename.com.conf
```
then inside `<VirtualHost *:80>` add these two lines

```
ServerName sitename.com
ServerAlias www.sitename.com
``` 

change the document root to the proper directory

```
DocumentRoot /var/www/example1.com/public_html

or

DocumentRoot /home/user/folder/directory/path
```

If the site lives outside of `var/www` folder open the config file and add this line

```
<Directory "/path/to/top/level-directory">
Require all granted
AllowOverride All
</Directory>
```

final file should look like

```
<VirtualHost *:80>

ServerAdmin webmaster@example1.com
ServerName sitename.com
ServerAlias www.sitename.com
DocumentRoot /home/tipzee/Projects/sitename.com
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

# if lives outside of var/www
<Directory "/home/tipzee/Projects">
Require all granted
AllowOverride All
</Directory>
```

Enable the new virtualhost

```
sudo a2ensite sitename.com.conf
```

Optional? Disable the default host file

```
sudo a2dissite 000-default.conf
```

Edit hosts file `sudo vim /etc/hosts` and add

```
127.0.0.1 sitename.com
```

Restart apache server.





