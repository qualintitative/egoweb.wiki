These are instructions for a machine running Ubuntu 14.10 with the latest Ubuntu / Debian repositories.  Open up a terminal on your server and execute the commands listed below.

Step 1) Install LAMP Server

> sudo apt-get update

> sudo apt-get install lamp-server^ git

When prompted whether or not to install, hit 'y' and press enter.  Remember the root password you enter when installing the mysql server.  You will need this password later.

Step 2) Configure Apache

> sudo nano /etc/apache2/apache2.conf

Under &lt;Directory /var/www/&gt;, change AllowOverride None to AllowOverride All
Ctrl + X and type Y to save.

Step 3) Enable the Apache rewrite and PHP Mcrypt modules

> a2enmod rewrite

> php5enmod mcrypt

> service apache2 restart

Step 4) Install the Egoweb PHP files into the Apache www directory.

> git clone https://github.com/qualintitative/egoweb

> rm -rf /var/www/*

> cp -r egoweb/egowebWebApp/. /var/www/html/


Step 5)  Configure MySQL Database

> mysql -p

> CREATE DATABASE egoweb DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;

> USE egoweb

> SOURCE ~/egoweb/sql/egoweb_db.sql

**For production servers, please replace _egowebpass_ in the command below with a password of your choice.  If Egoweb is the only database you're setting up in MySQL, you may re-use the root password from Step 1.  Otherwise, please use a different password.**

> CREATE USER 'egowebuser'@'localhost' IDENTIFIED BY '_egowebpass_';

> GRANT ALL PRIVILEGES ON egoweb.* TO 'egowebuser'@'localhost';

> quit

Step 6) Configure Yii by running initialize.sh

> cd /var/www/html

> ./initialize.sh

**For production servers, you will need to edit /var/www/html/protected/config/main.php.  Replace  _egowebpass_ in the database connection string with the password you used in Step 4.  For additional security, you may change the encryption key near the bottom of the configuration file.**

Step 7) Start Egoweb

Open a browser and go to "http://localhost" (Or replace localhost with your IP) to start using Egoweb.  You will be prompted to create an admin user with a name, email (which will be used as a username for logging in), and password.  **Please note that this is different from the database username and password which allows Egoweb to connect to the MySQL database.  You may want to use a different password than the one used in Step 4.**    After creating the user, you can log in to Egoweb with the user’s email and password.  Enjoy!