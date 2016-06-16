Download the latest zip file from this repo and extract its contents onto the Desktop. There is a "Master" branch as well as a "dev" branch. Dev has more updated code by testing is in progress.  

Windows cannot execute PHP scripts natively.  In order to run Egoweb in Windows, you will need to install WAMP Server.

Step 1) Install WAMP Server

*NOTE* You will probably need to install "Visual C++ Redistributable for Visual Studio 2012 Update 4" before moving onto the WAMP server software installation procedures described below. It is available at this link at the time of this writing (but it's possible it could change): http://www.microsoft.com/en-us/download/confirmation.aspx?id=30679. In some atttempts to install EgoWeb without this software installed first, there was a missing *.dll file that caused the wampserver install to break. This required uninstalling wampserver, deleting the remaining wamp folder and then starting the reinstallation process again after installing the Visual C++ file.  Therefore, we recommend installing this first before trying to install wampserver.  

Install wampserver by first going to http://www.wampserver.com/en/ and downloading the appropriate version.
This example was made using WAMP version 2.5, 64-bit.

**NOTE: We have at least oen example of a user who had installatin problems with WAMP 3.0 and the problem was fixed by using 2.5. Therefore we recommend 2.5!**


Select default options for the install.

Step 2) Start WAMP Server and services

If it's not already running after installation, start wampserver from the windows start menu. NOTE: this required an admin login to run after initial set up.
Locate the WAMP menu in system tray.  If the icon is not green, you may need to manually install a component.   For instance, I had to manually install Apache by going to Apache -> Service -> Install Service, then start it by going to Apache -> Service -> Start Service. 

Step 3) Edit httpd.conf

From the WAMP Menu, go to Apache -> httpd.conf.  In Notepad, search for the phrase "AllowOverride all" and remove the hash tag  character (“#”) immediately preceding it.  Save the file.


Step 4) Enable the rewrite module

From the WAMP menu, make sure Apache -> Apache Modules -> rewrite_module is checked.  Clicking on an unchecked module will enable it.


Step 5) Launch PHPMyAdmin

Click on the WAMP menu in the system tray, and visit PHPMyAdmin, a PHP Application that allows you to manage the MySQL server in WAMP.    A browser should open with PHPMyAdmin loaded.  The default username for PhpMyAdmin is "root".  If you are prompted for a password, leave it blank and log in.


Step 6) Create default egoweb database.

In the PHPMyAdmin browser window, click on "databases."  Under "Create database", put in "egoweb" for the database name (all lowercase) and select "utf8_general_ci" for the collation (recommended for fast performance).  Click create.  A new database named "egoweb" should appear in the left sidebar.


Step 7) Import database structure from SQL file

In the PHPMyAdmin browser window, click on "egoweb", then select "Import" from the top navigation bar.
Click on the file input under "File to import".  Find "egoweb_db.sql" in the “sql” folder among the extracted files on the desktop.  After the file is selected, click on "Go" at the bottom of the page.   The Egoweb database should now be populated with tables.


Step 8) Add user privileges to egoweb database

In the PHPMyAdmin browser window, click on "privileges" in the navigation menu, then click on the "Add User" link.  The default username is "egowebuser" and the default password is "egowebpass."  **For production servers, please replace _egowebpass_ with a password of your choice.  if you change this value you will need to change the corresponding value in the "main.php" config file**.  Select "Local" for the host field.  Click on "Go" at the bottom of the page.

Step 9) Install the Egoweb PHP files into the WAMP www directory.

Open the folder "C:\wamp\www" and delete the existing files.  You can open it from the WAMP menu by selecting "www directory" 
Locate the folder "app" among the extracted files on the desktop and copy its contents into "C:\wamp\www".  There should now be a new "index.php" file in the folder "C:\wamp\www".  

Step 10) Configure egoweb

In the folder “C:\wamp\www\protected", create a new folder named "runtime".
(UPDATE 2/5/15) In the folder "C\wamp\www", create a new folder called "assets".
In the folder “C:\wamp\www\protected\config", rename the file "main.php.example" to "main.php".  If you changed the default database password in step 8, you will need to edit this file and change the corresponding values under the "db" section.

Step 11) Start Egoweb

Open a browser and go to "http://localhost" to start using Egoweb.  You will be prompted to create an admin user.  After creating the user, you can log in to Egoweb with the user’s email and password.  Enjoy!

NOTE: The initial installation was conducted with an administrator account. A non-admin account could not run wampserver. We attempted to set up wampserver to automatically load at startup without administrative rights but have not figured that out yet. We will update the documentation when we identify reliable procedures.