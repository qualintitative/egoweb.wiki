Step 1) Install LAMP Server

> sudo apt-get update
> sudo apt-get install lamp-server^
> sudo apt-get install phpmyadmin

Step 2) Edit /etc/apache2/apache2.conf

> sudo nano /etc/apache2/apache2.conf

Under <Directory /var/www/>, change AllowOverride None to AllowOverride All

Ctrl + X and type Y to save.

Step 3) Enable the rewrite module

> a2enmod rewrite
> service apache2 restart

Step 4) Launch PHPMyAdmin


Step 5) Create default egoweb database.

In the PHPMyAdmin browser window, click on "databases."  Under "Create database", put in "egoweb" for the database name (all lowercase) and select "utf8_general_ci" for the collation (recommended for fast performance).  Click create.  A new database named "egoweb" should appear in the left sidebar.


Step 6) Import database structure from SQL file

In the PHPMyAdmin browser window, click on "egoweb", then select "Import" from the top navigation bar.
Click on the file input under "File to import".  Find "egoweb_db.sql" in the “sql” folder among the extracted files on the desktop.  After the file is selected, click on "Go" at the bottom of the page.   The Egoweb database should now be populated with tables.


Step 7) Add user privileges to egoweb database

In the PHPMyAdmin browser window, click on "privileges" in the navigation menu, then click on the "Add User" link.  The default username is "egowebuser" and the default password is "egowebpass" (if you change these values, you will need to change the corresponding value in the "main.php" config file).  Select "Local" for the host field.  Click on "Go" at the bottom of the page.


Step 8) Install the Egoweb PHP files into the Apache www directory.


Step 9) Configure egoweb

In the folder “/protected", create a new folder named "runtime".
In the folder “/protected/config", rename the file "main.php.example" to "main.php".  If you changed the default database password in step 8, you will need to edit this file and change the corresponding values under the "db" section.

Step 10) Start Egoweb

Open a browser and go to "http://localhost" to start using Egoweb.  You will be prompted to create an admin user.  After creating the user, you can log in to Egoweb with the user’s email and password.  Enjoy!

NOTE: The initial installation was conducted with an administrator account. A non-admin account could not run wampserver. We attempted to set up wampserver to automatically load at startup without administrative rights but have not figured that out yet. We will update the documentation when we identify reliable procedures.