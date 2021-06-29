**Before starting, we must clarify that the project needs to work in a system prepared with some additions that we will address during this documentation.**

#### This tutorial is based on Ubuntu 20.04.2.0 LTS

## Install PHP
write this command in terminal as root `apt-get install php` 

After the system completes the installation, make sure that it has been successfully installed through following command `PHP -v`

_We recommend that the version be PHP 7 and higher_

`sudo apt-get install php7.4`

After the installation is completed, we need to install the necessary plugins.

Requirement plugins:

```
sudo apt install php-curl php-cli php-mbstring git unzip  php7.4-mysql php7.4-dom php7.4-xml php7.4-xmlwriter phpunit php-mbstring php-xml
sudo apt install php-gd
```


## Install MySql
official website for [MySql](https://www.mysql.com/).

*Install the required packages*
```
sudo apt-get install mysql-server

sudo mysql -u root

create database PCP;

create user 'pcp'@'localhost' identified by 'pcppassword';
GRANT ALL PRIVILEGES ON PCP.* TO 'pcp'@'localhost' WITH GRANT OPTION; 
```

## Install NPM

`sudo apt install npm`

## Install Composer
official website for [Composer](https://getcomposer.org/).
write this command in terminal:
```
- php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
- php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
- php composer-setup.php
- php -r "unlink('composer-setup.php');"
- sudo mv composer.phar /usr/local/bin/composer
- alias composer='/usr/local/bin/composer'
```
To verify if composer is installed, run the following command `composer -V` 
The version installed in our device is *Composer version 2.0.9*
