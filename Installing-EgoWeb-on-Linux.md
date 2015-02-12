Step 1) Install LAMP Server

> sudo apt-get update

> sudo apt-get install lamp-server^ git

You will be prompted for a password for mysql server.  You will need this password later.

Step 2) Configure Apache

> sudo nano /etc/apache2/apache2.conf

Under <Directory /var/www/>, change AllowOverride None to AllowOverride All
Ctrl + X and type Y to save.

Step 3) Enable the Apache rewrite and PHP Mcrypt modules

> a2enmod rewrite

> php5enmod mcrypt

> service apache2 restart



Step 4)  Configure MySQL Database

> mysql -p

> CREATE DATABASE egoweb DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;

> USE egoweb

> SOURCE ~/egoweb/sql/egoweb_db.sql

> CREATE USER 'egowebuser'@'localhost' IDENTIFIED BY 'egowebpass';

> GRANT ALL PRIVILEGES ON egoweb.* TO 'egowebuser'@'localhost';

> quit



Step 5) Install the Egoweb PHP files into the Apache www directory.

> git clone https://github.com/qualintitative/egoweb

> rm -rf /var/www/*

> cp -r egoweb/egowebWebApp/. /var/www/



Step 6) Configure egoweb

In the folder “/var/www/protected/", create a new folder named "runtime".
In the folder “/protected/config", rename the file "main.php.example" to "main.php".  If you changed the default database password in step 8, you will need to edit this file and change the corresponding values under the "db" section.



Step 7) Start Egoweb

Open a browser and go to "http://localhost" (Or replace localhost with your IP) to start using Egoweb.  You will be prompted to create an admin user.  After creating the user, you can log in to Egoweb with the user’s email and password.  Enjoy!