## Through these steps, we will guide you to install Laravel and prepare the project on it.

### Install Node.js & nmp
write this command in terminal:

`sudo apt install nodejs`

To verify if nodejs installed, run the following command `node -v`

## Installing Visual Studio (optional)
write this command in terminal:

`sudo snap install --classic code`

That’s it. Visual Studio Code has been installed on your Ubuntu machine.

## Install Laravel
official website for [Laravelv](https://laravel.com/).
download the Laravel installer using Composer.
```
- composer global require "laravel/installer=~1.1"
- export PATH="~/.config/composer/vendor/bin:$PATH"
```
To verify if Laravel is installed, run the following command `laravel -V` 

Now you are ready to install the project on your device, Create a folder with the name PCP using command `mkdir PCP && cd PCP`

from inside the folder, pull the project from GitHub

```
git init
git pull https://github.com/albadi132/PCPAPP.git
```
now we will install the requirements using npm

`npm install`

then we create a file called .env using command `nano .env` and paste the following with the necessary changes.

```
APP_NAME=PCP
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost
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

Finally, build the application and run it through Larvel

```
npm run dev
php artisan serve
```

**recommand for mange mysql:**

https://docs.beekeeperstudio.io/


