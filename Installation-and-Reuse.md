Homebase is a web-based application that provides volunteer database and scheduling support
for the Ronald McDonald Houses in Portland and Bangor, Maine and Providence, Rhode Island.

Installation: Homebase runs on an Apache/MySQL/PHP server.  To download a server for your Mac, Windows, or Linux machine:
1.  (for Mac) visit https://www.mamp.info/en/downloads/
1.  (for Windows) visit https://www.mamp.info/en/mamp/windows/
1.  (for Ubuntu Linux) visit https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04

For more details on installing and setting up a MAMP server, go [here](https://github.com/megandalster/homebasedemo2017/wiki/Installing-and-Setting-Up-a-MAMP-Server)

Be sure your server is running on http://localhost before installing Homebase.  To install Homebase, 

1. Download [Homebase Demo](https://drive.google.com/drive/folders/1LPwZyPaewlBlhUtufcIDhzMYCMG5pWs6?usp=sharing), which has 2 files: homebasedemo2017.zip and homebasedb.sql
1. Create a MySQL database "homebasedb" on your server's localhost with user = password = "homebasedb"
1. Import the file "homebasedb.sql" into your newly created database homebasedb.
1. Uncompress the file "homebasedemo2017.zip" into the root directory of your server's localhost.
1. Point your browser to http://localhost/homebasedemo2017/index.php in the root directory.  You should see the Homebase login screen.  
1. Login with Admin7037806282 (same password) to get full administrative access to Homebase on your server.

Usage: Homebase can run stand-alone on a LAMP server or it can be embedded inside an iframe
in a browser, which provides easy access for your users.  An example of such an embedding is
shown at https://npfi.org/homebase-demo/.

Credits: The original version of Homebase was developed in 2008 by four Bowdoin College students and an instructor for the Ronald McDonald House in Portland, ME.  It was later revised and enhanced in 2011, 2013, and 2015 by other groups of students and installed in the RMH in Bangor, ME, Providence, RI, and Boston, MA. Homebase is currently maintained by NPFI (https://npfi.org).

License: GNU General Public License v3.0 (https://www.gnu.org/licenses/gpl.txt)

For more details on using Homebase as a project in a CO-FOSS course, see our book:
(https://npfi.org/teaching-resources/).
For any questions, please contact [Allen Tucker](mailto:allen@npfi.org).
