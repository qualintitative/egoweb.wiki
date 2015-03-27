Egoweb Mac OS X installation instructions 2015-03-26

Download the latest zip file from this repo and extract its contents onto the Desktop. There is a "Master" branch as well as a "dev" branch. Dev has more updated code by testing is in progress.

1) Install MAMP

Go to http://www.mamp.info/en/ and download the appropriate version.<br>
For this example, I installed version 3.1.<br>
Through this document, I use the default root password for MySQL "root"<br>

2) Configure MAMP

Start mamp app from Applications.<br>
In "Ports" tab, select "Set Web & MySQL Ports to 80 and 3306".<br>
Click "OO" to save, then click on Start Servers.  You should be taken to the MAMP WebStart page<br>

3) Create default egoweb database.

On the MAMP Webstart page, click on the link to PHPMyAdmin.
In the PHPMyAdmin browser window, click on "databases." Under "Create database", put in "egoweb" for the database name (all lowercase) and select "utf8_general_ci" for the collation (recommended for fast performance). Click create. A new database named "egoweb" should appear in the left sidebar.

4) Import database structure from SQL file

In the PHPMyAdmin browser window, click on "egoweb", then select "Import" from the top navigation bar. Click on the file input under "File to import". Find "egoweb_db.sql" in the “sql” folder among the extracted files on the desktop. After the file is selected, click on "Go" at the bottom of the page. The Egoweb database should now be populated with tables.

5) Add user privileges to egoweb database

In the PHPMyAdmin browser window, click on "privileges" in the navigation menu, then click on the "Add User" link. The default username is "egowebuser" and the default password is "egowebpass." For production servers, please replace egowebpass with a password of your choice. if you change this value you will need to change the corresponding value in the "main.php" config file. Select "Local" for the host field. Click on "Go" at the bottom of the page.

6) Turn on Show Hidden Files for Finder

This step is necessary to copy the hidden file .htaccess, which is necessary for Apache to set the configurations for EgoWeb.   Open up a terminal by going into the the Application Launcher and typing in "Terminal".  If you're running OS X Mavericks or Yosemite:

> defaults write com.apple.finder AppleShowAllFiles -boolean true ; killall Finder

if you're running OS X 10.8 or below, type the following command instead:

> defaults write com.apple.finder AppleShowAllFiles TRUE ; killall Finder

7) Install the Egoweb PHP files into the MAMP htdocs directory.

Go to the folder "/Applications/MAMP/htdocs". You can open it from the WAMP menu by Click on Go -> Go to Folder.. in Finder.  Locate the folder "egowebWebApp" among the extracted files on the desktop and copy its contents into "/Applications/MAMP/htdocs".  There should now be a file named "index.php" in the folder "/Applications/MAMP/htdocs".

8) Configure egoweb

In the folder “/Applications/MAMP/htdocs/protected/", create a new folder named "runtime". (UPDATE 2/5/15) In the folder "/Applications/MAMP/htdocs/", create a new folder called "assets". In the folder “/Applications/MAMP/htdocs/protected/config/", rename the file "main.php.example" to "main.php". If you changed the default database password in step 8, you will need to edit this file and change the corresponding values under the "db" section.

9) Start Egoweb

Open a browser and go to "http://localhost" to start using Egoweb. You will be prompted to create an admin user. After creating the user, you can log in to Egoweb with the user’s email and password. Enjoy!