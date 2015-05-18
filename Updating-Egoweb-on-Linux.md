This set of instructions assumes you followed the Linux setup instructions on this wiki to install Egoweb initially, and that there's a copy of egoweb in the ~/ folder.

After logging in, type these following commands:

    cd egoweb
    git pull
    cd ..
    rm -rf /var/www/*
    cp -r egoweb/egowebWebApp/. /var/www/html/
    cd /var/www/html
    ./initialize.sh