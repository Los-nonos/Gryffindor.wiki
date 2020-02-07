# La siguiente documentación explica paso a paso como configurar un droplet en Digital Ocean para levantar PHP y Laravel con ngnix

Para ingresar, debemos tener las key de ssh agregadas al server ([¿cómo hacerlo?](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2))

Correr los siguientes comandos:

`
apt-get update
`

`
apt-get install nginx
`

`
apt-get install mysql-server
`

`
apt-get install software-properties-common
`

`
add-apt-repository ppa:ondrej/php
`

`
apt-get update
`

`
apt-get install php7.3-fpm php7.3-zip php7.3-mysql php7.3-redis php7.3-xml php7.3-common php7.3-sqlite php7.3-curl php7.3-zmq php7.3-gd php7.3-imagick php7.3-mbstring php7.3-intl
`

`
apt-get install composer
`

`
apt-get install git
`
IMPORTANTE: Generar la SSH KEY (ssh-keygen -t rsa y cat ~/.ssh/id_rsa.pub) y vincularla en Github


Clonar en /var/www. cd repo-name composer install

`
cp .env.example .env
`

`
nano /etc/nginx/sites-available/default
`

Dar permisos

`
chgrp -R www-data storage bootstrap/cache
`

`
chmod -R ug+rwx storage bootstrap/cache
`

`
service nginx restart
`

`
service php7.3-fpm reload
`

`
php artisan key:generate
`

Para acceder al droplet:

`
ssh tu_user@ip_del_server
`