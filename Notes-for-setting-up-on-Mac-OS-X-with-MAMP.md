egoweb Mac laptop installation instructions 2014-05-06

These instructions are written while working from a github download of egoweb-master, dated 2014-05-06 The laptop I have is a 64-bit MacBook Pro.

Step 1) Install mamp. Go to http://www.mamp.info/en/ and download the appropriate version.

For this example, I installed version 3.0.5.
Through this document, I use the default root password for MySQL "root"
2) Configure mamp

Start mamp app from Applications.
In "General" tab, select "Run Apache/MySQL server as user" :"www(Apache" / mysql(MySQL)".
In "MySQL" tab, check "Allow network access to MySQL" checkbox.
Click "save" and restart mamp.
3) Create egoweb database

From the mamp folder, open MySQLWorkbench, and create a new connection: "Database"->"Manage Connections"
Connection Method: "Local Socket/Pipe"
Socket/Pipe Path: /Applications/MAMP/tmp/mysql/mysql.sock
Username: "root"
Password: "root"

When you're connected to MySQL, run these commands: create database egoweb; grant all on egoweb.* to 'egowebuser'@'localhost' identified by 'egowebpass'; grant all on egoweb.* to 'egowebuser'@'%' identified by 'egowebpass'; flush privileges;
3a) Install the egoweb database seed file

From the download, execute the entire .SQL file against the just-created egoweb database
I did it using MySQLWorkbench:
From the mamp folder, open MySQLWorkbench
Log in using root db and pass configured at install time [or the just-created egowebuser to check it]
Go to the "Server"->"Data Import" menu.
Select "Import from Self-Contained File" and select "egoweb" as the "Default Target Schema". 
Click "Start Import"

3b) To bootstrap a user with username 'egoweb' and password 'egoweb', execute this SQL in MySQLWorkbench: INSERT INTO user (email, password, name, lastActivity, permissions) VALUES ('egoweb', '9439e372e3fe923c18f2c60fb3a9e269:WPUEZ', 'egoweb', NOW(), '11');

4) Copy all of egoweb web into the a root directory directory. Don't make it a subdirectory; copy the files out.
Change the permissions of the directory to 777 using terminal Terminal "chmod -R 777 *"

5) Configure egoweb

edit /protected/config/main.php to point at the right database
eg, given the configuration above, edit the db settings thus: 'db'=>array( 'connectionString' => 'mysql:host=localhost;dbname=egoweb', 'username' => 'egowebuser', 'password' => "egowebpass", 'emulatePrepare' => true, 'charset' => 'utf8', )

6) Add an "egoweb" host to mamp apache. Go to "hosts" tab.
In "General" tab Add a new "Server name" called "egoweb". Set the document root to the path from step 4.
In "Extended" select "Options All". This should select all the Options checkboxes.
Click "Save" and restart mamp. 

7) That's it. Open a browser and point it to http://egoweb:8888/