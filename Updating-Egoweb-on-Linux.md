This set of instructions assumes you followed the Linux setup instructions on this wiki to install Egoweb initially, and that there's a copy of egoweb in the ~/ folder.

After logging in, type these following commands:

    cd egoweb
    git pull
    cd ..
    rm -rf /var/www/*
    cp -r egoweb/app/. /var/www/html/
    cd /var/www/html
    ./initialize.sh

After these commands are successfully run, open a browser and log in to the version of EgoWeb just updated.  Go to the following url extension of the egoweb url that is being updated:  

> ~/admin/migrate

If there are data base changes, these will be migrated into the existing data base and EgoWeb will be fully updated.  