## Install (un-tested)

#### Install php 7.0 and FPM

RHEL/Centos:

```bash
yum install yum-plugin-replace php70w-common php70w-fpm php70w-cli php70w-xml php70w-mbstring php70w-pecl-redis php70w-mcrypt php70w-mysqlnd php70w-opcache php70w-pdo php70w
systemctl enable php-fpm.service
# Configure FPM
sed -i 's/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' /etc/php.ini
sed -i 's/user = apache/user = nginx/g' /etc/php-fpm.d/www.conf
sed -i 's/group = apache/group = nginx/g' /etc/php-fpm.d/www.conf
sed -i 's/;listen.owner = nobody/listen.owner = nginx/g' /etc/php-fpm.d/www.conf
sed -i 's/;listen.group = nobody/listen.group = nginx/g' /etc/php-fpm.d/www.conf
sed -i 's/;listen.mode = 0660/listen.mode = 0660/g' /etc/php-fpm.d/www.conf
sed -i 's,listen = 127.0.0.1:9000,listen = /var/run/php-fpm.sock,g' /etc/php-fpm.d/www.conf
service php-fpm restart
```

#### Install composer

RHEL/Centos/Debian:

```bash
# Run as root
curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
```

#### Install NodeJS v6

RHEL/Centos 7.x:

```bash
yum groupinstall 'Development Tools'
curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -
yum -y install nodejs
npm install -g yarn
```

### Database:

```bash
yum install redis mariadb-server
systemctl enable redis
systemctl enable mysql
service mysql start
service redis start
mysql_secure_installation
mysql -u root -p
```

```mysql
create database oas_db;
GRANT ALL PRIVILEGES ON oas_db.* To 'oas_user'@'localhost' IDENTIFIED BY 'SECRET';
flush privileges;
```

##### Download Source

```bash
cd /usr/share/nginx/html
git clone https://github.com/MelonSmasher/OpenAlertSystem.git
chown -R nginx:nginx /usr/share/nginx/html/OpenAlertSystem/
su nginx
cd OpenAlertSystem/
cp .env.example .env
composer install --prefer-dist --no-scripts
yarn install
mkdir -p /usr/share/nginx/html/OpenAlertSystem/bootstrap/cache
mkdir -p /usr/share/nginx/html/OpenAlertSystem/storage/
chmod 0755 -R /usr/share/nginx/html/OpenAlertSystem/bootstrap/cache/
chmod 0755 -R /usr/share/nginx/html/OpenAlertSystem/storage/
```

#### Setup Nginx

```bash
mv /etc/nginx/nginx.conf /etc/nginx/nginx-conf.bak
cp /usr/share/nginx/html/OpenAlertSystem/support/nginx/nginx.conf.example /etc/nginx/nginx.conf
# For NON-SSL
cp /usr/share/nginx/html/OpenAlertSystem/support/nginx/oas.conf.example /etc/nginx/conf.d/oas.conf
# For SSL
cp /usr/share/nginx/html/OpenAlertSystem/support/nginx/oas.conf.ssl.example /etc/nginx/conf.d/oas.conf
```

#### Setup Laravel

```bash
cd /usr/share/nginx/html/OpenAlertSystem/
php artisan key:generate
php artisan jwt:generate
php artisan migrate --seed
composer dump-autoload -o
php artisan route:cache
php artisan api:cache
```

### Setup Queue Worker

```bash
yum install supervisor
mkdir /var/log/oas
systemctl enable supervisord.service
service supervisord start
cp /usr/share/nginx/html/OpenAlertSystem/support/supervisor/oas-worker.conf /etc/supervisord.d/oas-worker.conf
supervisorctl reread
supervisorctl update
supervisorctl start oas-worker:*
```