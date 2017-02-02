#Overview
The database in use for the website can be selected without editing any code. This allows multiple sets of robots.
#Selecting database
The database can be selected at the page 'secure/changeDB.php' The folder 'secure' is password protected. Users can be added to access this folder by adding users to the .htaccess folder in the apache server root directory. The command is
    htpasswd /var/www/frcteam4999.jordanpowers.net/.htpasswd <user>
The database can  be selected on the drop down list. To select an existing database, leave the "Add" field blank.
#New Database
A new database can be added by putting a new name in the "Add" field. It will be selected by default.