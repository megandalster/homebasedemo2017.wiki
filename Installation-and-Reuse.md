Homebase is a web-based application that provides database and scheduling support
for the Ronald McDonald Houses in Maine and Rhode Island.

Installation: Homeplate runs on an Apache/MySQL/PHP server. To install the demo version,

Download the 2 files: homebasedemo2017.zip and homebasedb.sql.
create a MySQL database "homeplatedb" on your server's localhost with database, user, and password = "homeplatedb"
Import the file "homeplatedb.sql" from your downloaded Demo Version into the database homeplatedb.
Uncompress the file "sh-homeplate.zip" into the root directory of your server's localhost.
Move the folder "homeplateftp1" into this same directory.
Set your browser to the file sh-homeplate/index.php in the root directory. You should see the Homeplate login screen.
Login with Admin1234567890 (same password) to get full administrative access to Homeplate on your server.
Usage: Homeplate can run stand-alone or it can be used in conjunction with Homeplate.mobile, an Android app that allows drivers to record and upload weights of food pickups and dropoffs on their truck routes. When running stand-alone, Homeplate may be embedded inside an iframe in a browser, which provides easy access for your users. An example of such an embedding is shown at https://npfi.org/homebase-demo.

Credits: Homeplate was developed in 2012 by Hartley Brody, Richardo Hopkins, Nicholas Wetzel, and Allen Tucker. Since then, it has been significantly upgraded and is currently maintained by NPFI (https://npfi.org).

License: GNU General Public License v3.0 (https://www.gnu.org/licenses/gpl.txt)