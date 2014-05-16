egoweb laptop installation instructions
2014-04-24 

These instructions are written while working from a github download of egoweb-master, dated 2014-04-24
The laptop I have is a 64-bit Windows 7 laptop

Step 1)

After downloading the EgoWeb.zip file from this repository:

Install wampserver.  Go to http://www.wampserver.com/en/ and download the appropriate version.
 - For this example, I installed version 2.4, 64-bit
 - Nothing unusual in the install; default options all the way
 - This also required microsoft "vc redist", downloaded straight from Microsoft
 - I got it here, but it's possible this could change:
http://www.microsoft.com/en-us/download/details.aspx?id=14632
 - Through this document, I have left the root password for MySQL blank

2) Configure wampserver
 - If it's not already running after installation, start wampserver from the windows start menu.  NOTE: this required an admin login to run after initial set up.
- In the wamp menu in the system tray, enable the rewrite module
 - Edit httpd.conf. In the settings for the root directory [ <Directory /> ], add "AllowOverride all"
 - restart apache/wamp

3) Create egoweb database
 - From the wamp menu in the system tray, open a mysql console, and run these commands:
 create database egoweb;
 grant all on egoweb.* to 'egowebuser'@'localhost' identified by 'egowebpass';
 grant all on egoweb.* to 'egowebuser'@'%' identified by 'egowebpass';
 flush privileges;

3a) Install the egoweb database seed file
 - From the download, execute the entire .SQL file against the just-created egoweb database
 - I did it using phpmyadmin:
   * click on the system tray icon, and visit phpmyadmin
   * log in using root db and pass configured at install time [or the just-created egowebuser to check it]
   * go to the "egoweb" database on the left side, then click on the "import" tab in the main panel
   * Browse to the sql file, and import it

3b) To bootstrap a user with username 'egoweb' and password 'egoweb', execute this SQL, which I do through the 'SQL' tab in phpmyadmin:
INSERT INTO user (email, password, name, lastActivity, permissions)
 VALUES
  ('egoweb', '9439e372e3fe923c18f2c60fb3a9e269:WPUEZ', 'egoweb', NOW(), '11');

4) Copy all of egoweb web into the root directory; by default this is c:/wamp/www/. Don't make it a subdirectory; copy the files out.

5) Configure egoweb
 - edit /protected/config/main.php to point at the right database
 - eg, given the configuration above, edit the db settings thus:
                'db'=>array(
                        'connectionString' => 'mysql:host=localhost;dbname=egoweb',
                        'username' => 'egowebuser',
                        'password' => "egowebpass",
                        'emulatePrepare' => true,
                        'charset' => 'utf8',
                )

6) That should be it. Open a browser and point it to http://localhost

NOTE: The initial installation was conducted with an administrator account.  A non-admin account could not run wampserver. We attempted to set up wampserver to automatically load at startup without administrative rights but have not figured that out yet.  We will update the documentation when we identify reliable procedures.
