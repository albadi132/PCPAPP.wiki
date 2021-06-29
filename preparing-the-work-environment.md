**Before starting, we must clarify that the project needs to work in a system prepared with some additions that we will address during this documentation.**

#### This tutorial is based on Ubuntu 20.04.2.0 LTS

## Install PHP
write this command in terminal as root `apt-get install php` 

After the system completes the installation, make sure that it has been successfully installed through following command `PHP -v`

_We recommend that the version be PHP 7 and higher_

After the installation is completed, we need to install the necessary plugins.

Requirement plugins:
- phpunit

`sudo apt-get install -y phpunit`
- php-mysql

`sudo apt-get install php-mysql`
- GD library

`sudo apt install php-gd`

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

