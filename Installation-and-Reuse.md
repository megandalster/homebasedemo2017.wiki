Homebase is a web-based application that provides volunteer database and scheduling support
for the Ronald McDonald Houses in Portland and Bangor, Maine and Providence, Rhode Island.

**Installation**: Homebase runs on an Apache/MySQL/PHP server.  For details on installing and setting up a MAMP server, go [here](https://github.com/megandalster/homebasedemo2017/wiki/Setting-Up-a-MAMP-Server).

Be sure your MAMP server is running before installing Homebase.  Also, be sure you have your GitHub account name and token, which that will be needed in Step 4 below.

To obtain a GitHub token, you will need to verify your email, as follows:
1.  Log into GitHub using your account name and password.
1.  In the upper-right corner of any page, click your profile photo, then click Settings. 
1.  In the "Access" section of the sidebar, click 
    - Emails. (if it does not say *unverified* then you have already verified your email
    - Under your email address, click Resend verification email. 
    - GitHub will send you an email with a link in it. After you click that link, you'll be taken to your GitHub dashboard and see a confirmation banner. 

In the upper-right corner of any page, click your profile photo, then click Settings. 

In the left sidebar, click 
•  Developer settings. 

•  In the left sidebar, click Personal access tokens. 
•  Click Generate new token. 
•  Give your token a descriptive name. 
•  To give your token an expiration, select the Expiration drop-down menu, then click a default or use the calendar picker.  Either do it to the end of the semester or no expiration date 
•  Select the scopes, or permissions, you'd like to grant this token. To use your token to access repositories from the command line, select repo.

•  Click Generate token. 


Step 4
•  To set up for code sharing with your team, one member should mirror the github repository megandalster/homebasedemo2017 into your team's own github repository, yourgithubaccount/yourteamsrepo.
Log into yourgithubaccount 
On github, create or access the blank repository yourteamsrepo 
In a terminal window, execute the following commands: 
cd /Applications/MAMP/htdocs (on Windows, it's c:\MAMP\htdocs)
git clone https://github.com/megandalster/homebasedemo2017 
cd homebasedemo2017
git push --mirror https://github.com/yourgithubaccount/yourteamsrepo 
You will need your account name and the token you created in step 3.5. not your password


To install Homebase, 

1. Download the database [homebasedb.sql](https://drive.google.com/file/d/12zEW0YIhjNu9e_yyYXcpABukxxYJU0qA/view?usp=sharing).
1. On your phpmyadmin page, create a MySQL database "homebasedb" on your server's localhost with user = password = "homebasedb"
    - Select User Accounts --> New User
    - Fill in the boxes as shown (set password = homebasedb)
![](https://github.com/megandalster/homebasedemo2017/blob/master/images/newuser.png)
    - Scroll to the bottom and hit **Go**
    - Your new database "homebasedb" should now appear in the list of databases on the left of your phpmyadmin page.
1. On your phpmyadmin page, import your downloaded database "homebasedb.sql" into your newly created database with the same name.
    - Select "homebasedb" on the list of databases on the left.
    - Select **Import** from the top menu, and choose the file homebasedb.sql from your Downloads as shown below:
![](https://github.com/megandalster/homebasedemo2017/blob/master/images/import.png)
    - Scroll to the bottom and hit **Go**
1. To set up for code sharing with your team, one member should mirror the github repository _megandalster/homebasedemo2017_ into your team's own github repository, _yourgithubaccount/yourteamsrepo_.
    - Log into _yourgithubaccount_
    - On github, create or access the blank repository _yourteamsrepo_
    - In a terminal window, execute the following commands:
        - cd /Applications/MAMP/htdocs (on Windows, it's c:\MAMP\htdocs)
        - git clone https://github.com/megandalster/homebasedemo2017
        - cd homebasedemo2017
        - git push --mirror https://github.com/yourgithubaccount/yourteamsrepo 
            - You will need your GitHub account name and token here, not your password.  
1. Each team member should then clone this mirror into their own local directory.
    - In a terminal window, execute the following commands:
        - cd /Applications/MAMP/htdocs (on Windows, it's c:\MAMP\htdocs)
        - git clone https://github.com/yourgithubaccount/yourteamsrepo

1. Each team member can then point their browser to http://localhost/yourteamsrepo/index.php.  You should see the following Homebase login screen.
![](https://github.com/megandalster/homebasedemo2017/blob/master/images/login.png)  
1. Login with Username = Password = Admin7037806282 to get full administrative access to Homebase on your server.

**Usage**: Homebase can run stand-alone on a MAMP server such as this one, or it can be embedded in a Web page inside an "iFrame" such as the one shown at https://npfi.org/homebase-demo/.

**Credits**: The original version of Homebase was developed in 2008 by four Bowdoin College students and an instructor for the Ronald McDonald House in Portland, ME.  It was later revised and enhanced in 2011, 2013, and 2015 by other groups of students for use at the Ronald McDonald Houses in Bangor, ME, Providence, RI, and Boston, MA. Homebase is currently maintained by NPFI (https://npfi.org).

**License**: GNU General Public License v3.0 (https://www.gnu.org/licenses/gpl.txt)

For more details on using Homebase as a project in a CO-FOSS course, see our book:
(https://npfi.org/teaching-resources/).
For any other questions, please contact [Allen Tucker](mailto:allen@npfi.org).
