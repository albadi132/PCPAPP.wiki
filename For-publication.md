## Through these steps, we will guide you to install Apache2 and prepare the project on it.

**We start by updating the system**

```
sudo apt update
sudo apt upgrade
```

**Install apache server using the following command**

`sudo apt-get install apache2`

After that, you can see the main page of the Apache Server when going to the domain or IP, **Note** You must open port 80 in the system.

**We move to the preparation of the project and change the home page of Apache**

We begin by moving to the following path `cd /var/www`

delete the main file and create a new file for the project

```
sudo rm -rf html/
sudo mkdir pcp
```

move inside the file and assign the appropriate permissions

```
cd pcp
sudo chown -R ubuntu:ubuntu .
sudo chmod 775 .
ls -al
```

We download the project from github

```
git init
git pull https://github.com/albadi132/PCPAPP.git
```


now we will install the requirements using npm

`npm install`

then we create a file called .env using command `nano .env` and paste the following with the necessary changes.

```
APP_NAME=PCP
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=http://domain
APP_SECRET=

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=PCP
DB_USERNAME=pcp
DB_PASSWORD=pcppassword

BROADCAST_DRIVER=log
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=smtp.googlemail.com
MAIL_PORT=465
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=ssl
MAIL_FROM_ADDRESS=null
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

```
Note:

In `APP_SECRET` write any SECRET key for your app

If you use the same settings and database, there is no need for you to change except these fields. You must put the application email and password.

```
MAIL_USERNAME=
MAIL_PASSWORD=
```

If you do not want to use the email, you will need to change some things within the codes because the accounts must be activated through a message that reaches the email.

**also we install the requirements composer**

`composer install`

**Now we create a key for the project and database tables**

```
php artisan key:generate
php artisan migrate

```

**We then move on to change the Apache Server settings so that it works within the project file**

`cd /etc/apache2`

disable default settings

`sudo a2dissite 000-default.conf`

Go to the path and delete all the files inside `cd sites-available`

The names of the files may be different, so view them by `ls` deleting them with the following command

`sudo rm -f FILENAME`

Create a new config file

`sudo nane pcp.conf`

**Copy the following with a change according to what you have in these three options**

> ServerAdmin 
> ServerName 
> ServerAlias 


```
<VirtualHost *:80>
ServerAdmin EMAIL
ServerName domain.com
ServerAlias www.domain.com
DocumentRoot /var/www/pcp/public
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
<Directory /var/www/pcp>
Require all granted
AllowOverride All
Options Indexes Multiviews FollowSymLinks
</Directory>
</VirtualHost> 
```

**Set the configuration file and restart the server**

```
sudo a2ensite pcp.conf
sudo systemctl reload apache2.service
sudo a2enmod rewrite
sudo systemctl reload apache2
```
**Finally, we move to the project file and set the appropriate permissions**

```
sudo chown -R www-data storage
sudo chown -R www-data storage/framework
sudo chown -R public
sudo chmod g+w -R storage
sudo chmod g+w -R storage/framework
sudo chmod g+w -R storage/framework/sessions/
sudo chmod g+w -R storage/logs/
sudo chmod g+w -R public
 ```
Now the project should be working and you can view it through the domain or IP, But you need to create an account and change the permissions to admin manually from mysql console 



