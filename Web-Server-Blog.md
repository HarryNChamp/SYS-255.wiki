Step by step guide for the exam:

Install EPEL Repository:
sudo yum -y install epel-release

Install Nginx:
sudo yum -y install nginx

systemctl start nginx
systemctl enable nginx

netstat -plntu

Configure Firewall:
firewall-cmd --add-service=http --permanent
firewall-cmd --reload

rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm

sudo yum -y install php70w-fpm php70w-mcrypt php70w-curl php70w-cli php70w-mysql php70w-gd php70w-xsl php70w-json php70w-intl php70w-pear php70w-devel php70w-common php70w-mbstring php70w-tidy php70w-zip php70w-soap curl

Edit the php.ini config:
cgi.fix_pathinfo=0

Then, edit the pool config file:
vim /etc/php-fpm.d/www.conf

user = nginx 
group = nginx

listen = /var/run/php-fpm.soak

listen.owner = nginx
 listen.group = nginx
 listen.mode = 0660

Uncomment the PHP-FPM environment.

env[HOSTNAME] = $HOSTNAME
 env[PATH] = /usr/local/bin:/usr/bin:/bin
 env[TMP] = /tmp
 env[TMPDIR] = /tmp
 env[TEMP] = /tmp

systemctl start php-fpm
systemctl enable php-fpm

netstat -pl | grep php

Install MariaDB:

yum install -y mariadb mariadb-server

systemctl start mariadb
systemctl enable mariadb

mysql_secure_installation

You'll be asked to set password, follow these steps.

Set root password? [Y/n] Y
 Remove anonymous users? [Y/n] Y
 Disallow root login remotely? [Y/n] Y
 Remove test database and access to it? [Y/n] Y
 Reload privilege tables now? [Y/n] Y

mysql -u root -p

create database bookstackdb;
create user bookstack@localhost identified by 'bookstack@';
grant all privileges on bookstackdb.* to bookstack@localhost identified by 'bookstack@';
flush privileges;
exit;

Go to the home directory and download the installer using curl.
cd ~/
curl -sS https://getcomposer.org/installer | php

Then you'll get the 'composer.phar' file in your home directory. Move the file to the '/usr/bin' directory and try the 'composer' command as shown below.

mv composer.phar /usr/bin/composer
composer -v

Before installing 'BookStack', install git on your system.
yum -y install git

Now create new '/var/www' directory.
mkdir -p /var/www

Go to that directory and clone the BookStack source code using the git command.
cd /var/www
git clone https://github.com/BookStackApp/BookStack.git --branch release --single-branch

Go to the 'BookStack/' directory and install all PHP Dependencies needed using composer command as shown below.

cd BookStack/
composer install

Now copy the environment configuration file '.env.example' and edit it using vim.
cp .env.example .env
vim .env

Then, change everything with your database info as shown below.
(# Database details
 DB_HOST=localhost
 DB_DATABASE=bookstackdb
 DB_USERNAME=bookstack
 DB_PASSWORD=bookstack@

Then, change the ownership permissions of the 'BookStack' directory to the 'nginx' user and group.

chown -R nginx:nginx /var/www/BookStack

In the root application directory '/var/www/BookStack', run the following commands.

php artisan key:generate
php artisan migrate

Go to the '/etc/nginx' directory and create new virtual host file 'bookstack.conf' under the 'conf.d/' directory using vim editor.
cd /etc/nginx
vim conf.d/bookstack.conf

Paste configuration below.

server {
   listen 80;
   server_name book.hakase-labs.co;
   root /var/www/BookStack/public;
 
   access_log  /var/log/nginx/bookstack_access.log;
   error_log  /var/log/nginx/bookstack_error.log;
 
   client_max_body_size 1G;
   fastcgi_buffers 64 4K;
 
   index  index.php;
 
   location / {
     try_files $uri $uri/ /index.php?$query_string;
   }
 
   location ~ ^/(?:\.htaccess|data|config|db_structure\.xml|README) {
     deny all;
   }
 
   location ~ \.php(?:$|/) {
     fastcgi_split_path_info ^(.+\.php)(/.+)$;
     include fastcgi_params;
     fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
     fastcgi_param PATH_INFO $fastcgi_path_info;
     fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
   }
 
   location ~* \.(?:jpg|jpeg|gif|bmp|ico|png|css|js|swf)$ {
     expires 30d;
     access_log off;
   }
 }

Now test nginx configuration and make sure there is no error, then restart the nginx service.

nginx -t
systemctl restart nginx

![image](https://github.com/HarryNChamp/SYS-255/assets/112408779/39b03f86-0cae-4b28-8059-dbaca8a2e529)


















