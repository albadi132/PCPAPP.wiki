
 cd /var/www
 sudo rm -rf html/
sudo mkdir pcp
cd pcp
ls -al
sudo chown -R ubuntu:ubuntu .
sudo chmod 775 .
ls -al

git init

gitt pull link

npm install

nano .env

composer install

 php artisan key:generate

php artisan migrate


cd /etc/apache2
ls
ls sites-enabled/
sudo a2dissite 000-default.conf

cd sites-available/
rm all 
 sudo rm -f file

sudo nane pcp.conf

sudo a2ensite pcp.conf
sudo systemctl reload apache2.service

sudo chown -R www-data storage
sudo chown -R www-data storage/framework
sudo chmod g+w -R storage
sudo chmod g+w -R storage/framework
sudo chmod g+w -R storage/framework/sessions/
sudo chmod g+w -R storage/logs/




